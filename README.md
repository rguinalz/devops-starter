<<<<<<< HEAD
![Docker](https://img.shields.io/badge/Docker-Container-blue?logo=docker)

![Python](https://img.shields.io/badge/Python-3.11-yellow?logo=python)

![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-blue?logo=kubernetes)

![Terraform](https://img.shields.io/badge/Terraform-IaC-purple?logo=terraform)
=======
### 🚀 DevOps Starter Project

Projeto prático de DevOps criado para demonstrar conhecimentos em:

- Docker
- Containerização
- APIs com Flask
- GitHub
- CI/CD
- Kubernetes
- Terraform
- Cloud Computing

---

### 📌 Objetivo

Criar uma aplicação simples utilizando Flask e executar em um container Docker, simulando um ambiente real utilizado em projetos DevOps.

---

### 🧱 Arquitetura do Projeto

```text
Usuário
   ↓
Navegador
   ↓
Docker Container
   ↓
Flask API
```

---

### 📁 Estrutura do Projeto

```text
devops-starter/
│
├── app/
│   ├── main.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── kubernetes/
│
├── terraform/
│
├── monitoring/
│
└── README.md
```

---

### 🐍 Tecnologias Utilizadas

- Python
- Flask
- Docker
- Git
- GitHub

---

### ⚙️ Como Executar o Projeto

### 1️⃣ Clonar repositório

```bash
git clone https://github.com/rguinalz/devops-starter.git
```

---

### 2️⃣ Entrar na pasta

```bash
cd devops-starter/app
```

---

### 3️⃣ Build da imagem Docker

```bash
docker build -t devops-app .
```

---

### 4️⃣ Rodar o container

```bash
docker run -p 5000:5000 devops-app
```

---

### 5️⃣ Abrir no navegador

```text
http://localhost:5000
```

---

### ✅ Resultado Esperado

```json
{
  "message": "Projeto DevOps funcionando 🚀"
}
```

---

### 🐳 Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "main.py"]
```

---

### 📦 requirements.txt

```text
flask
```

---

### 🧠 Conceitos Aprendidos

- Containerização
- Build de imagens Docker
- Execução de containers
- Exposição de portas
- APIs REST
- Versionamento com Git
- Integração com GitHub

---

### 🚀 Próximos Passos

- CI/CD com GitHub Actions
- Docker Hub
- Kubernetes
- Terraform
- AWS
- Monitoramento com Prometheus e Grafana

---

### 👨‍💻 Autor

## Ronaldo Guinalz Filho

Estudante focado em:
- Cloud Computing
- DevOps
- Docker
- Kubernetes
- AWS

---

# ⭐ Projeto em evolução

Este projeto será evoluído continuamente com novas tecnologias e práticas DevOps.
>>>>>>> 2dab383d8fc2b69ff3de632e92585a1278439d47
