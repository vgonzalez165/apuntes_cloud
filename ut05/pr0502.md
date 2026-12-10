```
----------------- ADMINISTRACIÓN DE SISTEMAS INFORMATICOS EN RED ----------------
---------------------------------------------------------------------------------

Módulo:                     Computación en la nube (Optativa II)
Profesor:                   Víctor J. González
Unidad de Trabajo:          UT04. Redes y conectividad en la nube
Práctica:                   PR0502. Variables, salidas, modularización y `for_each` en Terraform
Resultados de aprendizaje:  RA3
```

# PR0502: Variables, salidas, modularización y `for_each` en Terraform

## 1. Conceptos teóricos previos

### 1.1. Organización de un proyecto Terraform en varios ficheros

Terraform carga automáticamente todos los ficheros `.tf` de un directorio y los trata como una única configuración lógica. Separar responsabilidades facilita el mantenimiento y la lectura:

- `versions.tf`: Versiones requeridas de Terraform y de los *providers*, además de la configuración del proveedor.
- `variables.tf`: Declaración de variables de entrada (`variable`), sus tipos y reglas de validación.
- `terraform.tfvars` (y ficheros `*.tfvars`): Valores asignados a las variables para un entorno concreto.
- `main.tf`: Recursos (`resource`), fuentes de datos (`data`), valores locales (`locals`) y llamadas a módulos (`module`).
- `outputs.tf`: Valores que Terraform muestra al finalizar `terraform apply` y que pueden exponerse entre módulos.

### 1.2. Variables de entrada (`variable`) y precedencia

Las variables permiten parametrizar el código sin modificar su estructura. Admiten tipos (`string`, `number`, `bool`, `list(...)`, `map(...)`, `object(...)`) y bloques `validation` para rechazar valores inválidos antes de consultar la API del proveedor.

Cuando una variable aparece en varios lugares, Terraform aplica este orden de prioridad (de menor a mayor):

1. Valor `default` en `variables.tf`.
2. Variables de entorno `TF_VAR_<nombre>`.
3. Ficheros `terraform.tfvars` o `*.auto.tfvars`.
4. Fichero indicado con `-var-file="archivo.tfvars"`.
5. Argumento directo `-var="clave=valor"` en la línea de comandos.


### 1.3. `locals` y `output`

- **`locals`:** definen expresiones o valores internos reutilizables dentro del módulo (por ejemplo, un prefijo de nombres o etiquetas comunes) mediante `local.<nombre>`.
- **`output`:** exponen información útil tras el despliegue (URLs, IPs, comandos de conexión) y permiten que un módulo raíz consuma datos producidos por un módulo hijo.


### 1.4. Módulos locales y meta-argumento `for_each`

* **Módulo local:** Cualquier subcarpeta con ficheros `.tf` invocada mediante `module "<nombre>" { source = "./ruta/al/modulo" }`. Las `variable` del módulo son sus parámetros de entrada y sus `output` son sus valores de retorno (`module.<nombre>.<salida>`). Cada vez que se añade un módulo nuevo o cambia su `source`, hay que ejecutar `terraform init`.
* **`for_each`:** Meta-argumento que permite crear varias copias de un `resource` o de un `module` a partir de un `map(...)` o un `set(string)`. Dentro del bloque se accede a la clave actual con `each.key` y a su valor con `each.value`.

---

## 2. Preparación del entorno

1. Inicia tu laboratorio en **AWS Academy Learner Lab** y abre **AWS CloudShell** (o tu terminal local si tienes salida de red hacia AWS).
2. Verifica que tienes generada tu clave SSH (`~/.ssh/asir_cloud.pub`). Si no existe, créala:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ssh-keygen -t ed25519 -f ~/.ssh/asir_cloud -N ""

```

3. Crea el directorio de trabajo para esta práctica:

```bash
mkdir -p ~/cloud-asir/practica02
cd ~/cloud-asir/practica02

```

---

## 3. Apartado 1: Parametrización, variables, `locals` y `outputs`

### Paso 1: Crear `versions.tf`

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

```

*Qué hace:* Fija la versión mínima de Terraform (`>= 1.5.0`), declara el *provider* oficial `hashicorp/aws` (`~> 5.0`) y configura la región de AWS a partir de la variable `var.aws_region`.

### Paso 2: Crear `variables.tf`

```hcl
variable "aws_region" {
  description = "Region de AWS donde se desplegara la infraestructura"
  type        = string
  default     = "us-east-1"
}

variable "environment" {
  description = "Entorno de despliegue (dev, staging, prod)"
  type        = string
  default     = "dev"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "El entorno debe ser dev, staging o prod."
  }
}

variable "project_name" {
  description = "Prefijo identificativo del proyecto"
  type        = string
  default     = "asir-web"
}

variable "instance_type" {
  description = "Tipo de instancia EC2"
  type        = string
  default     = "t3.micro"
}

variable "allowed_ssh_cidr" {
  description = "Rango CIDR autorizado para acceso SSH"
  type        = string
}

variable "public_key_path" {
  description = "Ruta local a la clave publica SSH"
  type        = string
  default     = "~/.ssh/asir_cloud.pub"
}

```

*Qué hace:* Declara las variables de entrada con su tipo (`string`), valores por defecto cuando aplica y una regla `validation` en `environment` para aceptar únicamente `dev`, `staging` o `prod`.

### Paso 3: Crear `terraform.tfvars`

Obtén tu IP pública actual con `curl -s [https://checkip.amazonaws.com](https://checkip.amazonaws.com)` y crea `terraform.tfvars` sustituyendo `<TU_IP_PUBLICA>`:

```hcl
environment      = "dev"
project_name     = "portal-asir"
instance_type    = "t3.micro"
allowed_ssh_cidr = "<TU_IP_PUBLICA>/32"

```

*Qué hace:* Asigna los valores concretos para el despliegue por defecto del proyecto, restringiendo el acceso SSH a tu IP pública en formato CIDR `/32`.

### Paso 4: Crear `main.tf` con `locals` y recursos base

```hcl
locals {
  name_prefix = "${var.project_name}-${var.environment}"

  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

resource "aws_key_pair" "deployer" {
  key_name   = "${local.name_prefix}-key"
  public_key = file(pathexpand(var.public_key_path))
  tags       = local.common_tags
}

resource "aws_security_group" "web_sg" {
  name        = "${local.name_prefix}-sg"
  description = "Cortafuegos parametrizado para ${local.name_prefix}"

  ingress {
    description = "HTTP publico"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "SSH restringido"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.allowed_ssh_cidr]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = merge(local.common_tags, {
    Name = "${local.name_prefix}-sg"
  })
}

resource "aws_instance" "web" {
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = var.instance_type
  key_name               = aws_key_pair.deployer.key_name
  vpc_security_group_ids = [aws_security_group.web_sg.id]

  user_data = <<-EOF
              #!/bin/bash
              apt-get update -y
              apt-get install -y nginx
              cat <<HTML > /var/www/html/index.html
              <h1>Entorno: ${var.environment}</h1>
              <p>Proyecto: ${var.project_name}</p>
              <p>Host: $(hostname)</p>
              HTML
              systemctl enable nginx
              systemctl restart nginx
              EOF

  tags = merge(local.common_tags, {
    Name = "${local.name_prefix}-server"
  })
}

```

*Qué hace:*

* `locals`: Calcula `name_prefix` y `common_tags` para evitar repetir nombres compuestos y etiquetas en todos los recursos.
* `data "aws_ami" "ubuntu"`: Busca la última AMI oficial de Ubuntu 24.04 LTS (`amd64`, `hvm`, `gp3`) de Canonical.
* `aws_key_pair.deployer`: Expande `~` con `pathexpand(...)`, lee la clave pública con `file(...)` y la registra en AWS.
* `aws_security_group.web_sg`: Crea el grupo de seguridad con HTTP (`80`) abierto, SSH (`22`) limitado a `var.allowed_ssh_cidr` y salida (`egress`) abierta.
* `aws_instance.web`: Lanza la instancia EC2 parametrizada e instala Nginx con una página que refleja el entorno y el proyecto.

### Paso 5: Crear `outputs.tf` y probar

```hcl
output "web_url" {
  description = "URL de acceso al servidor web"
  value       = "http://${aws_instance.web.public_ip}"
}

output "ssh_command" {
  description = "Comando listo para conectar por SSH"
  value       = "ssh -i ~/.ssh/asir_cloud ubuntu@${aws_instance.web.public_ip}"
}

```

*Qué hace:* Expone la URL HTTP y el comando SSH completo usando la IP pública asignada a `aws_instance.web`.

Ejecuta:

```bash
terraform init
terraform validate
terraform apply

```

Después prueba a lanzar `terraform plan -var="environment=staging"` para ver cómo cambia el plan sin modificar el fichero, y ejecuta `terraform destroy` antes de pasar al Apartado 2.

---

## 4. Apartado 2: Creación y uso de un módulo local (`web_node`)

Crea la carpeta del módulo:

```bash
mkdir -p ~/cloud-asir/practica02/modules/web_node

```

### Paso 1: Ficheros del módulo `modules/web_node`

**`modules/web_node/variables.tf`**

```hcl
variable "node_name" {
  description = "Nombre identificador del nodo"
  type        = string
}

variable "ami_id" {
  description = "ID de la AMI a utilizar"
  type        = string
}

variable "instance_type" {
  description = "Tipo de instancia EC2"
  type        = string
}

variable "key_name" {
  description = "Nombre del par de claves SSH en AWS"
  type        = string
}

variable "security_group_ids" {
  description = "Lista de IDs de Security Groups"
  type        = list(string)
}

variable "welcome_message" {
  description = "Texto personalizado para la portada web"
  type        = string
}

variable "tags" {
  description = "Mapa de etiquetas comunes"
  type        = map(string)
  default     = {}
}

```

*Qué hace:* Define la interfaz de entrada del módulo `web_node` (parámetros que el módulo raíz debe suministrar para crear un nodo).

**`modules/web_node/main.tf`**

```hcl
resource "aws_instance" "this" {
  ami                    = var.ami_id
  instance_type          = var.instance_type
  key_name               = var.key_name
  vpc_security_group_ids = var.security_group_ids

  user_data = <<-EOF
              #!/bin/bash
              apt-get update -y
              apt-get install -y nginx
              cat <<HTML > /var/www/html/index.html
              <h1>${var.welcome_message}</h1>
              <p>Nodo: ${var.node_name} | Host: $(hostname)</p>
              HTML
              systemctl enable nginx
              systemctl restart nginx
              EOF

  tags = merge(var.tags, {
    Name = var.node_name
  })
}

```

*Qué hace:* Encapsula la creación de una instancia EC2 con Nginx y una portada personalizada con `var.welcome_message` y `var.node_name`.

**`modules/web_node/outputs.tf`**

```hcl
output "public_ip" {
  description = "IP publica de la instancia"
  value       = aws_instance.this.public_ip
}

output "instance_id" {
  description = "ID de la instancia en AWS"
  value       = aws_instance.this.id
}

```

*Qué hace:* Devuelve hacia el módulo raíz la IP pública y el ID de instancia creados dentro del módulo.

### Paso 2: Invocar el módulo desde el `main.tf` raíz y actualizar `outputs.tf`

Sustituye `resource "aws_instance" "web"` en `~/cloud-asir/practica02/main.tf` por dos llamadas al módulo:

```hcl
module "nodo_frontend" {
  source = "./modules/web_node"

  node_name          = "${local.name_prefix}-frontend"
  ami_id             = data.aws_ami.ubuntu.id
  instance_type      = var.instance_type
  key_name           = aws_key_pair.deployer.key_name
  security_group_ids = [aws_security_group.web_sg.id]
  welcome_message    = "Portal Publico - Frontend"
  tags               = local.common_tags
}

module "nodo_admin" {
  source = "./modules/web_node"

  node_name          = "${local.name_prefix}-admin"
  ami_id             = data.aws_ami.ubuntu.id
  instance_type      = var.instance_type
  key_name           = aws_key_pair.deployer.key_name
  security_group_ids = [aws_security_group.web_sg.id]
  welcome_message    = "Panel de Administracion"
  tags               = local.common_tags
}

```

*Qué hace:* Instancia dos servidores independientes (`nodo_frontend` y `nodo_admin`) reutilizando el mismo código del módulo `web_node`.

Actualiza `outputs.tf` raíz:

```hcl
output "frontend_url" {
  value = "http://${module.nodo_frontend.public_ip}"
}

output "admin_url" {
  value = "http://${module.nodo_admin.public_ip}"
}

```

*Qué hace:* Muestra las URLs de ambos nodos leyendo sus respectivas salidas (`public_ip`).

Ejecuta `terraform init` y `terraform apply`, comprueba ambas URLs con `curl` y revisa `terraform state list`.

---

## 5. Apartado 3: Despliegue múltiple con `for_each`

En lugar de escribir un bloque `module` por cada servidor, vamos a generar varios nodos dinámicamente a partir de un mapa.

### Paso 1: Añadir la variable `web_nodes` en `variables.tf`

```hcl
variable "web_nodes" {
  description = "Mapa de nodos web a desplegar (clave = rol/nombre, valor = mensaje de portada)"
  type        = map(string)
  default = {
    frontend = "Portal Publico"
    admin    = "Panel Admin"
    api      = "Servidor API"
  }
}

```

*Qué hace:* Define una variable de tipo `map(string)` donde cada clave identifica el nodo y cada valor establece el texto de bienvenida de su página web.

### Paso 2: Usar `for_each` en `main.tf` raíz

Sustituye los bloques `module "nodo_frontend"` y `module "nodo_admin"` por un único bloque con `for_each`:

```hcl
module "web_nodes" {
  source   = "./modules/web_node"
  for_each = var.web_nodes

  node_name          = "${local.name_prefix}-${each.key}"
  ami_id             = data.aws_ami.ubuntu.id
  instance_type      = var.instance_type
  key_name           = aws_key_pair.deployer.key_name
  security_group_ids = [aws_security_group.web_sg.id]
  welcome_message    = each.value
  tags               = local.common_tags
}

```

*Qué hace:* Crea una instancia del módulo `web_node` por cada entrada de `var.web_nodes`, usando `each.key` para construir el nombre del nodo y `each.value` para el mensaje de portada.

### Paso 3: Exponer todas las URLs en `outputs.tf` con una expresión `for`

Actualiza `outputs.tf` raíz:

```hcl
output "web_urls" {
  description = "Mapa de URLs de todos los nodos desplegados"
  value = {
    for k, m in module.web_nodes : k => "http://${m.public_ip}"
  }
}

```

*Qué hace:* Construye un mapa `{ clave = "http://IP_PUBLICA" }` recorriendo todas las instancias del módulo `module.web_nodes`.

Aplica los cambios con `terraform apply`, comprueba `terraform state list` (verás direcciones con claves como `module.web_nodes["frontend"].aws_instance.this`) y verifica cada URL con `curl`.

---

## 6. Retos de ampliación (sin guía paso a paso)

1. **Validación de `instance_type`:** Añade un bloque `validation` a `variable "instance_type"` en `variables.tf` para permitir solo `["t3.micro", "t3.small", "t2.micro"]`. Comprueba el error al ejecutar `terraform plan -var="instance_type=m5.large"`.
2. **Fichero de variables para otro entorno:** Crea un fichero `prod.tfvars` con `environment = "prod"` y un conjunto distinto de nodos en `web_nodes` (por ejemplo, `web` y `metrics`), y comprueba el plan con `terraform plan -var-file="prod.tfvars"`.

---

## 7. Limpieza final

Al terminar, elimina todos los recursos de AWS:

```bash
terraform destroy

```

---

## 8. Criterios de entrega

Entrega el código del proyecto (incluyendo `modules/web_node/` y `prod.tfvars`, sin `.terraform/` ni `terraform.tfstate`) junto con capturas de:

1. El despliegue con el módulo y con `for_each` (`outputs` y respuesta de `curl` en al menos dos nodos).
2. La prueba de validación del Reto 1 (`m5.large`) y el `terraform plan` con `prod.tfvars` del Reto 2.
3. La salida final de `terraform destroy`.