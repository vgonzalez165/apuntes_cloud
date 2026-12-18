```
----------------- ADMINISTRACIÓN DE SISTEMAS INFORMATICOS EN RED ----------------
---------------------------------------------------------------------------------

Módulo:                     Computación en la nube (Optativa II)
Profesor:                   Víctor J. González
Unidad de Trabajo:          UT04. Redes y conectividad en la nube
Práctica:                   PR0501. Primer despliegue con Terraform y cloud-init
Resultados de aprendizaje:  RA3
```

# PR0502: Primer despliegue con Terraform y `cloud-init`



## 1. Conceptos teóricos previos

### 1.1. Infraestructura como Código (IaC) declarativa

En lugar de crear máquinas manualmente desde una consola web o mediante scripts paso a paso (enfoque **imperativo**), con Terraform describes **qué infraestructura quieres tener** (enfoque **declarativo**) en ficheros de texto con sintaxis **HCL** (*HashiCorp Configuration Language*). Terraform calcula por sí solo qué acciones debe ejecutar para alcanzar ese estado.

### 1.2. Arquitectura básica de Terraform

- **Providers (Proveedores):** complementos que permiten a Terraform comunicarse con la API de una plataforma (AWS, Azure, Google Cloud, Proxmox/libvirt, Docker, etc.).
- **Resources (Recursos):** cada elemento de infraestructura que gestionamos (una instancia EC2, un grupo de seguridad, una red, etc.).
- **Data Sources (Fuentes de datos):** consultas de solo lectura a la API del proveedor para obtener información ya existente (por ejemplo, el ID de la última imagen oficial de Ubuntu o la VPC por defecto).
- **Archivo de estado (`terraform.tfstate`):** fichero JSON donde Terraform guarda el mapeo entre tu código HCL y los recursos reales creados en la nube. **Nunca debe editarse manualmente ni subirse a repositorios públicos.**

### 1.3. Ciclo de vida fundamental

1. `terraform init`: descarga los *providers* necesarios y prepara el directorio de trabajo.
2. `terraform fmt` / `terraform validate`: formatea el código y comprueba que la sintaxis y referencias son válidas.
3. `terraform plan`: compara tu código con el estado actual y muestra un **plan de ejecución** (qué se va a crear `+`, modificar `~` o destruir `-`) sin aplicar cambios reales.
4. `terraform apply`: ejecuta los cambios en la nube y actualiza `terraform.tfstate`.
5. `terraform destroy`: elimina todos los recursos gestionados por el proyecto para evitar consumo de crédito.

### 1.4. Aprovisionamiento inicial con `cloud-init` (`user_data`)

Las imágenes *cloud* de Linux incluyen el servicio **`cloud-init`**, que se ejecuta automáticamente durante el **primer arranque** de la instancia. En AWS EC2, el script que pasamos en el atributo `user_data` se ejecuta como `root` al iniciar la máquina, permitiendo instalar paquetes y arrancar servicios sin intervención manual.



## 2. Preparación del entorno

Esta práctica la realizaremos en AWS Academy desde la terminal Cloud Shell. Alternativamente, si la realizas desde tu propio equipo puedes utilizar AWS CLI.

Como CloudShell no tiene instalado Terraform, lo primero que haremos será instalarlo. Para ello, ejecuta las siguientes sentencias en el terminal:

```bash
mkdir -p ~/bin /tmp/tf-install && cd /tmp/tf-install
TF_VERSION="1.17.3"
curl -fsSLO "https://releases.hashicorp.com/terraform/${TF_VERSION}/terraform_${TF_VERSION}_linux_amd64.zip"
unzip -q "terraform_${TF_VERSION}_linux_amd64.zip"
mv terraform ~/bin/
cd ~ && rm -rf /tmp/tf-install
```

Para verificar que la instalación es correcta, ejecuta `ls -l ~/bin/terraform` y comprueba que el archivo existe y tiene permisos de ejecución. A continuación, comprueba que podemos ejecutarlo con `terraform version`.



Si estás trabajando en CloudShell, tienes que tener en cuenta lo siguiente:

- **Persistencia y límites:** todo lo que guardes en tu *home* (`~`, incluyendo `~/bin` y tus carpetas de prácticas) persiste entre sesiones de CloudShell, aunque el entorno se puede reiniciar si pasa mucho tiempo inactivo o se cierra el laboratorio. Conviene que descargues o subas a Git tu código al terminar cada práctica.
- **No olvides `terraform destroy`:** aunque trabajes desde CloudShell, los recursos EC2, *Security Groups* o balanceadores que crees siguen corriendo en tu cuenta de AWS Academy hasta que ejecutes `terraform destroy` o caduque la sesión del laboratorio.



## 3. Desarrollo de la práctica

Crea un directorio de trabajo limpio para la práctica:

```bash
mkdir -p ~/cloud-asir/pr0501
cd ~/cloud-asir/pr0501
```

### Paso 1: Configurar el proveedor y buscar una AMI oficial

Crea el fichero `main.tf` con el proveedor `aws` y un bloque `data` que obtenga automáticamente la última imagen oficial de **Ubuntu Server 24.04 LTS** (arquitectura `x86_64`) publicada por Canonical:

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
  region = "us-east-1"
}

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # ID oficial de Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}
```

El **bloque `terraform`** define las restricciones mínimas de versión del binario de Terraform y declara que el proyecto necesita el provider oficial de AWS (`hashicorp/aws`) dentro de la rama 5.x (~> 5.0), que Terraform descargará durante `terraform init`.

El **bloque `provider aws`** configura el provider de AWS para que todas las llamadas a la API (creación, consulta o borrado de recursos) se realicen en la región `us-east-1`, tomando las credenciales de tu sesión activa o de CloudShell.

El **bloque `data "aws ami" "ubuntu"`** consulta a AWS (sin crear ningún recurso) para localizar la imagen oficial más reciente (`most_recent = true`) de Ubuntu 24.04 LTS (amd64, disco gp3, virtualización hvm) publicada por Canonical (`099720109477`), y expone su ID mediante `data.aws_ami.ubuntu.id`.


### Paso 2: Definir el cortafuegos (*Security Group*)

Por defecto, AWS bloquea todo el tráfico entrante hacia una instancia. Añade a `main.tf` un *Security Group* que permita tráfico HTTP (puerto `80`) y SSH (puerto `22`), así como todo el tráfico saliente necesario para descargar paquetes:

```hcl
resource "aws_security_group" "web_sg" {
  name        = "asir-p1-web-sg"
  description = "Permite trafico HTTP y SSH para la practica 1"

  ingress {
    description = "HTTP desde cualquier origen"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "SSH desde cualquier origen"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    description = "Todo el trafico saliente"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "asir-p1-web-sg"
  }
}

```

### Paso 3: Definir la instancia EC2 con `user_data`

Añade el recurso `aws_instance` al final de `main.tf`. El script en `user_data` instalará **Nginx** y generará una página web que muestre el nombre de host y la IP privada de la máquina:

```hcl
resource "aws_instance" "web_server" {
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = "t3.micro"
  vpc_security_group_ids = [aws_security_group.web_sg.id]

  user_data = <<-EOF
              #!/bin/bash
              apt-get update -y
              apt-get install -y nginx
              HOSTNAME=$(hostname)
              IP_PRIVADA=$(hostname -I | awk '{print $1}')
              cat <<HTML > /var/www/html/index.html
              <!DOCTYPE html>
              <html>
              <head><meta charset="utf-8"><title>ASIR Cloud - Practica 1</title></head>
              <body>
                <h1>Despliegue automatizado con Terraform</h1>
                <p><strong>Hostname:</strong> $HOSTNAME</p>
                <p><strong>IP Privada:</strong> $IP_PRIVADA</p>
              </body>
              </html>
              HTML
              systemctl enable nginx
              systemctl restart nginx
              EOF

  tags = {
    Name = "asir-p1-web"
  }
}
```

El **bloque `resource "aws_instance" "web_server"` despliega una máquina virtual EC2 de tipo `t3.micro` usando la AMI obtenida en el bloque data y tu Security Group (`vpc_security_group_ids`), y ejecuta en el primer arranque el script de `user_data` para instalar Nginx, generar una página HTML con el hostname y la IP privada de la instancia y arrancar el servicio web.

### Paso 4: Inicializar, validar y desplegar

Ejecuta en orden los siguientes comandos:

```bash
terraform init
terraform fmt
terraform validate
terraform plan

```

Revisa la salida del `plan` (debe indicar `Plan: 2 to add, 0 to change, 0 to destroy`) y aplica los cambios con `terraform apply`


## 4. Verificación e inspección del estado

1. **Inspecciona los recursos creados por Terraform:**

```bash
terraform state list
terraform state show aws_instance.web_server
```

2. **Localiza la IP pública** (`public_ip`) en la salida anterior y comprueba el servicio web tras esperar unos 30–45 segundos a que finalice `cloud-init`:
```bash
curl http://<PUBLIC_IP>
```


3. **Comprueba la idempotencia:** vuelve a ejecutar `terraform plan` sin modificar nada. Debe responder: *No changes. Your infrastructure matches the configuration.*


## 5. Acceso a la instancia creada con SSH

Vamos ahora a inyectar una clave SSH a la instancia creada para poder conectarnos a ella. Sigue los siguientes pasos:



### Paso 1: Generar el par de claves SSH (`ed25519`)

Genera la clave privada y la clave pública en CloudShell

### Paso 2: Declarar el recurso `aws_key_pair` en `main.tf`

Añade un recurso `aws_key_pair` en tu `main.tf` leyendo el contenido de `~/.ssh/asir_cloud.pub` con la función `file(...)`:

```hcl
resource "aws_key_pair" "asir_key" {
  key_name   = "asir-p1-key"
  public_key = file("~/.ssh/asir_cloud.pub")
}
```

El **bloque `resource "aws_key_pair" "asir_key"`** lee tu clave pública local (`~/.ssh/asir_cloud.pub`) con la función `file(...)` y la registra en AWS EC2 con el nombre `asir-p1-key` para poder inyectarla en las instancias que crees y conectarte por SSH.


### Paso 3: Asociar `key_name` a la instancia EC2 en `main.tf`

Edita el bloque `resource "aws_instance" "web_server"` para añadir el atributo `key_name`:

```hcl
resource "aws_instance" "web_server" {
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = "t3.micro"
  key_name               = aws_key_pair.asir_key.key_name
  vpc_security_group_ids = [aws_security_group.web_sg.id]

  user_data = <<-EOF
              #!/bin/bash
              apt-get update -y
              apt-get install -y nginx
              HOSTNAME=$(hostname)
              IP_PRIVADA=$(hostname -I | awk '{print $1}')
              cat <<HTML > /var/www/html/index.html
              <!DOCTYPE html>
              <html>
              <head><meta charset="utf-8"><title>ASIR Cloud - Practica 1</title></head>
              <body>
                <h1>Despliegue automatizado con Terraform</h1>
                <p><strong>Hostname:</strong> $HOSTNAME</p>
                <p><strong>IP Privada:</strong> $IP_PRIVADA</p>
              </body>
              </html>
              HTML
              systemctl enable nginx
              systemctl restart nginx
              EOF

  tags = {
    Name = "asir-p1-web"
  }
}

```


### Paso 4: Ejecutar `terraform plan` y observar el reemplazo de la instancia

Con la instancia de la práctica ya creada, ejecuta:

```bash
terraform fmt
terraform validate
terraform plan
```

Observa lo siguiente:

1. Verás que se creará `aws_key_pair.asir_key` (`+ create`).
2. Sobre `aws_instance.web_server`, Terraform marcará **`-/+ destroy and then create replacement`** (y junto a `key_name` indicará `# forces replacement`).
3. Esto se debe a que en AWS EC2, el par de claves SSH se inyecta al lanzar la instancia y no puede modificarse *en caliente* sobre una instancia ya existente, por lo que Terraform debe destruir la máquina actual y crear una nueva (que también recibirá una **nueva IP pública**).
---

### Paso 5: Aplicar los cambios y obtener la nueva IP pública

Aplica el plan:

```bash
terraform apply
```

Como la instancia se ha recreado, consulta su nueva IP pública:

```bash
terraform state show aws_instance.web_server | grep -E "public_ip|public_dns"

```

Confirma que el comando devuelve una dirección `public_ip` válida y que `terraform state list` muestra `aws_key_pair.asir_key` y `aws_instance.web_server`.
---

### Paso 6: Conectar por SSH como `ubuntu` y revisar `/var/log/cloud-init-output.log`

Asegura los permisos de la clave privada y conéctate a la instancia (en imágenes oficiales de Ubuntu el usuario por defecto es `ubuntu`):

```bash
chmod 600 ~/.ssh/asir_cloud
ssh -i ~/.ssh/asir_cloud ubuntu@<NUEVA_IP_PUBLICA>

```

Una vez dentro de la instancia remota, inspecciona el registro de ejecución de `user_data` / `cloud-init`:

```bash
sudo cat /var/log/cloud-init-output.log
```

También puedes revisar solo las últimas líneas o comprobar que Nginx quedó activo:

```bash
sudo tail -n 30 /var/log/cloud-init-output.log
systemctl status nginx --no-pager

```


## 6. Limpieza final

Cuando hayas acabado la práctica, destruye todos los recursos creados con `terraform destroy`.


## 7. Criterios de entrega

Entrega en el repositorio del módulo un archivo comprimido que contenga:

- Un breve documento en PDF o Markdown con capturas de:
  1. La salida de `terraform plan` del reto 2 (donde se aprecie el reemplazo de la instancia) y del reto 3 (actualización *in-place*).
  2. El fichero `main.tf` final
  3. La respuesta del navegador o `curl` mostrando la página web desplegada.
  4. La salida de `terraform destroy` confirmando `Destroy complete!`.