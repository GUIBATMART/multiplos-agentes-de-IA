# 🤖 Sistema Multi-Agentes com CrewAI

Este projeto implementa um sistema de **Multi-Agentes de Inteligência Artificial** utilizando CrewAI, com foco na colaboração entre agentes para execução de tarefas complexas e resolução de problemas de negócio.

---

## 📌 Objetivo

Construir uma arquitetura de agentes inteligentes capazes de:

- Trabalhar de forma colaborativa
- Executar tarefas específicas
- Compartilhar contexto entre si
- Gerar respostas mais precisas e eficientes

Além disso, o projeto inclui a **exposição via API** e **deploy com Docker**, permitindo integração com aplicações externas.

---

## 🧠 Arquitetura

O sistema é composto por:

- **Agentes** → Responsáveis por tarefas específicas  
- **Tasks (Tarefas)** → Definem o que deve ser executado  
- **Tools** → Ferramentas utilizadas pelos agentes  
- **Crew (Time de Agentes)** → Orquestra a execução  

Fluxo básico:

Cliente → API → CrewAI → Agentes → Resposta

---

## ⚙️ Tecnologias Utilizadas

- Python
- CrewAI
- Docker
- APIs REST
- LLM (Modelos de Linguagem)

---

## 🚀 Funcionalidades

- Criação de múltiplos agentes especializados  
- Orquestração automática de tarefas  
- Roteamento entre agentes  
- Integração com ferramentas externas  
- Exposição do sistema via API  
- Deploy containerizado com Docker  

---

## 🐳 Deploy com Docker

### 1. Build da imagem
```bash
docker build -t crewai-multi-agents .
