```
----------------- ADMINISTRACIÓN DE SISTEMAS INFORMATICOS EN RED ----------------
---------------------------------------------------------------------------------

Módulo:                     Computación en la nube (Optativa II)
Profesor:                   Víctor J. González
Unidad de Trabajo:          UT04. Redes y conectividad en la nube
Práctica:                   PR0501. Despliegue en Docker con Terraform
Resultados de aprendizaje:  RA3
```

# PR0501: Despliegue en Docker con Terraform

## 1. Conceptos teóricos previos

### 1.1. Infraestructura como Código (IaC) declarativa

En la administración tradicional, la infraestructura suele levantarse a golpe de clic en una consola o mediante *scripts* imperativos que detallan **cada paso y su orden** (por ejemplo: *comprueba si existe la red; si no, créala; luego lanza el contenedor; si ya existía, salta el paso*). Este enfoque se vuelve frágil cuando crece el entorno, ya que el orden de ejecución, los errores a mitad de proceso o los cambios manuales dejan el sistema en un estado difícil de reproducir.

Con **Terraform** trabajas con un enfoque **declarativo** en ficheros de texto con sintaxis **HCL** (*HashiCorp Configuration Language*): tú defines **el estado final deseado** de los recursos y Terraform construye un **grafo de dependencias** para decidir qué crear, qué actualizar o qué eliminar, y en qué orden hacerlo.

- **Idempotencia:** ejecutar la misma configuración varias veces produce el mismo resultado final sin duplicar recursos ni romper lo que ya está bien. Si el estado real ya coincide con tu código y con el estado registrado, Terraform no hace cambios.
- **Reproducibilidad y control de versiones:** al ser texto plano, el código de infraestructura puede revisarse, versionarse en Git y replicarse de forma consistente entre distintos entornos o equipos.
- **Inmutabilidad frente a mutación:** en muchos casos, modificar un atributo que no admite cambios en caliente implica reemplazar el recurso (destruir el anterior y crear uno nuevo) en lugar de parchearlo sobre la marcha.


### 1.2. Arquitectura básica de Terraform

- **Providers (Proveedores):** *plugins* que actúan como traductores entre la lógica de Terraform y la API de un sistema o plataforma (AWS, Azure, Google Cloud, Proxmox/libvirt, Docker, etc.). Cada proveedor define qué tipos de recursos y fuentes de datos existen y cómo se crean, leen, actualizan o borran.
- **Resources (Recursos):** bloques `resource "<tipo>" "<nombre_local>"` que representan elementos de infraestructura gestionados por el ciclo de vida de Terraform (un contenedor, una red virtual, una máquina virtual o una regla de cortafuegos). Su nombre local sirve para referenciarlos desde otros bloques dentro del proyecto.
- **Data Sources (Fuentes de datos):** bloques `data "<tipo>" "<nombre_local>"` de **solo lectura** que consultan información existente en la plataforma o en el entorno sin crear ni modificar nada (por ejemplo, buscar el ID de una imagen base o consultar un recurso ya creado fuera del proyecto).
- **Archivo de estado (`terraform.tfstate`):** fichero JSON donde Terraform asocia cada recurso declarado en HCL con su identificador real en la plataforma y guarda sus atributos actuales y dependencias. Actúa como memoria de trabajo para detectar cambios futuros y evitar consultar o recrear todo desde cero. **Nunca debe editarse manualmente ni subirse a repositorios públicos** (puede contener datos sensibles o identificadores internos y su corrupción desincroniza la infraestructura real).


### 1.3. Ciclo de vida fundamental

1. **`terraform init`:** inicializa el directorio de trabajo, descarga los *providers* declarados (y los módulos locales o remotos si los hubiera) y genera el fichero de bloqueo de dependencias (`.terraform.lock.hcl`) para fijar las versiones usadas.
2. **`terraform fmt` / `terraform validate`:** `terraform fmt` aplica el formato estándar de HCL a los ficheros `.tf` para mejorar su legibilidad; `terraform validate` comprueba que la sintaxis, los tipos y las referencias internas entre bloques sean coherentes sin conectarse al proveedor.
3. **`terraform plan`:** lee la configuración HCL, consulta el estado actual (`terraform.tfstate` y, cuando aplica, el estado real en la plataforma) y calcula las diferencias. Muestra un plan detallado con los símbolos `+` (crear), `~` (actualizar *in-place* o reemplazar) y `-` (destruir) sin aplicar ningún cambio.
4. **`terraform apply`:** tras pedir confirmación (salvo que se indique `-auto-approve`), ejecuta las operaciones planificadas sobre el proveedor y actualiza `terraform.tfstate` con el nuevo estado resultante.
5. **`terraform destroy`:** calcula el plan inverso para eliminar todos los recursos gestionados por el proyecto respetando sus dependencias y actualiza el estado en consecuencia, evitando dejar recursos huérfanos o consumiendo recursos/créditos innecesarios.




## 2. Preparación del entorno

1. Comprueba que **Docker Desktop** está iniciado y responde en PowerShell o CMD con `docker version` y `docker context ls`.
2. Crea una carpeta de herramientas y otra de trabajo en tu perfil de usuario:
    ```powershell
    mkdir "$env:USERPROFILE\bin"
    mkdir "$env:USERPROFILE\cloud-asir\pr0501-docker"
    cd "$env:USERPROFILE\cloud-asir\pr0501-docker"

    ```
3. Descarga el binario oficial de Terraform para Windows (`amd64`), extrae `terraform.exe` en `$env:USERPROFILE\bin` y añádelo a las **variables de entorno de usuario** (`Path` -> `Nuevo` -> `C:\Users\TU_USUARIO\bin`). Abre una nueva terminal y comprueba con `terraform version`.


## 3. Desarrollo (`main.tf`)

Crea el fichero `main.tf` dentro de `cloud-asir\pr0501-docker` con los bloques que siguen.

### Bloque 1: `terraform` y `provider "docker"`

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 4.0"
    }
  }
}

provider "docker" {
  host = "npipe:////./pipe/docker_engine"
}

```

**¿Qué hace?**

Indica la versión mínima de Terraform, descarga el *provider* oficial `kreuzwerker/docker` (rama 4.x) y lo conecta al motor de Docker Desktop en Windows mediante su *named pipe* local.


### Bloque 2: Imagen y red aislada (`docker_image` y `docker_network`)

```hcl
resource "docker_image" "nginx" {
  name         = "nginx:alpine"
  keep_locally = true
}

resource "docker_network" "lab_net" {
  name = "asir-pr0501-red"
}
```

**¿Qué hace?**

- `docker_image.nginx`: Obtiene la imagen ligera `nginx:alpine` y la mantiene en la caché local (`keep_locally = true`) incluso si se destruye el recurso en Terraform.
- `docker_network.lab_net`: Crea una red virtual `asir-pr0501-red` para conectar los contenedores entre sí sin mezclarlos con otras pruebas.

### Bloque 3: Varios contenedores con `count` (`docker_container`)

```hcl
resource "docker_container" "web" {
  count = 2

  name  = "asir-web-${count.index + 1}"
  image = docker_image.nginx.image_id

  networks_advanced {
    name = docker_network.lab_net.name
  }

  ports {
    internal = 80
    external = 8081 + count.index
  }
}
```

**¿Qué hace?**

Usa `count = 2` para desplegar **dos contenedores** (`asir-web-1` y `asir-web-2`) basados en la imagen descargada. Conecta ambos a la red `asir-pr0501-red` y publica el puerto interno `80` de cada contenedor hacia los puertos `8081` y `8082` de Windows (`8081 + count.index`) para evitar conflictos de puertos.


### Bloque 4: Salida (`output`) con las URLs de acceso

```hcl
output "urls_contenedores" {
  description = "URLs locales de los contenedores desplegados"
  value = [
    for c in docker_container.web : "http://localhost:${c.ports[0].external}"
  ]
}

```

**¿Qué hace?**

Recorre los contenedores creados con una expresión `for` y muestra al final de `terraform apply` las direcciones `http://localhost:8081` y `http://localhost:8082`.



## 4. Despliegue, comprobación y limpieza

1. Inicializa, valida y previsualiza los cambios:

    ```powershell
    terraform init
    terraform fmt
    terraform validate
    terraform plan
    ```
2. Aplica la configuración y comprueba los contenedores:
    ```powershell
    terraform apply
    docker ps
    terraform state list
    ```
3. Abre en el navegador (o comprueba con `curl.exe`) `http://localhost:8081` y `http://localhost:8082`.
4. Destruye toda la infraestructura creada al terminar:
    ```powershell
    terraform destroy

    ```



## 5. Retos de ampliación (sin guía paso a paso)

1. **Escalar a tres nodos:** cambia `count = 2` a `count = 3` en `docker_container.web`, ejecuta `terraform plan` y comprueba qué recurso se añade (`1 to add, 0 to change, 0 to destroy`) sin tocar los dos contenedores ya existentes.
2. **Página personalizada por contenedor:** añade un bloque `upload` dentro de `docker_container.web` para escribir un `/usr/share/nginx/html/index.html` distinto en cada réplica indicando su índice (`count.index + 1`), aplica los cambios y verifica en el navegador que cada puerto muestra un texto diferente. Puedes consultar la documentación [aquí](https://registry.terraform.io/providers/kreuzwerker/docker/latest/docs/resources/container#upload-1)



