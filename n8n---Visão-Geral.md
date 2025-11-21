# Visão Geral do n8n

O **n8n** é uma ferramenta de automação de fluxos (workflows) de código aberto que permite integrar serviços, APIs e sistemas internos de maneira simples e eficiente. Com ele, você pode criar processos automatizados sem necessidade de programação avançada, utilizando uma interface visual baseada em nós.

Principais características:

* Plataforma open-source.
* Interface visual intuitiva para criação de fluxos.
* Suporte a dezenas de integrações nativas.
* Possibilidade de criar scripts personalizados.
* Execução local, em contêiner ou hospedada.

---

# Como Logar, Baixar e Usar o n8n

## 1. Como Baixar o n8n

O n8n pode ser instalado de diversas formas. As maneiras mais comuns são:

### **Via npm (Node.js)**

1. Certifique-se de que o Node.js está instalado.
2. Execute:

   ```bash
   npm install n8n -g
   ```

### **Via Docker**

Caso prefira usar contêiner:

```bash
docker run -it --rm \
  -p 5678:5678 \
  n8nio/n8n
```

---

## 2. Como Logar no n8n

Após a instalação, execute o n8n:

```bash
n8n start
```

O sistema iniciará um servidor local acessível em:

```
http://localhost:5678
```

Na primeira vez, você será solicitado um usuario e senha no qual voce cadastrou pelo link enviado pela nossa equipe.

---

## 3. Como Usar o n8n

Após acessar o painel:

### **Criar um Workflow**

1. Clique em **Add Node**.
2. Escolha um serviço (ex.: HTTP Request, Google Sheets, Slack etc.).
3. Conecte os nós arrastando e soltando.
4. Configure cada nó conforme suas credenciais ou parâmetros.

### **Executar o Workflow**

* Pressione **Execute Workflow** para testar.
* Salve o fluxo para execução automática.

### **Recursos Úteis**

* Aba **Executions** mostra execuções anteriores.
* Aba **Credentials** gerencia conexões com serviços externos.

---

Caso queira expandir com exemplos práticos, screenshots ou boas práticas, posso adicionar!
