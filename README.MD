# Projeto 3 - Testes de Compartilhamento de Carros (Urban Routes)

## 📌 Contexto
Este projeto faz parte do **3º Sprint do Bootcamp de QA da TripleTen**.  
O objetivo é **testar a funcionalidade de compartilhamento de carros** do aplicativo **Urban Routes** em diferentes ambientes e resoluções de tela.

---

## 🌐 Ambientes de Teste
- **Google Chrome** → resolução **800x600**  
- **Firefox** → resolução **1920x1080**

---

## 🎯 Objetivos do Projeto
1. Preparar documentação de teste para o **layout e a funcionalidade** do formulário de reserva.  
2. Criar **checklists de validação** do layout e das janelas de funcionalidade.  
3. Escrever **casos de teste** para o botão **"Reservar"**.  
4. Escrever **casos de teste** para a função de **locação de carro**.  

---

## 📝 Etapas da Tarefa

### 1. Checklist do Layout do Formulário de Reserva
- Escolher uma corrida (exemplo: **Luxury**).  
- Validar:
  - Ortografia correta dos textos.  
  - Disposição e alinhamento dos elementos.  
  - Aparência dos campos e botões.  
  - Mapa de navegação centralizado na interface.  
- Validar pop-ups:
  - `"Carro reservado"`  
  - `"Você tem certeza que quer cancelar sua viagem?"`  
  - `"Viagem cancelada"`

---

### 2. Checklist da Funcionalidade
#### Janelas:
- **Método de pagamento**  
- **Adicionar cartão**

📌 **Técnicas utilizadas:**  
- Particionamento em **classes de equivalência**.  
- **Análise de valores-limite**.  
- Testes **positivos e negativos**.  

Exemplo:  
- **Número do cartão**:  
  - Classe válida: 16 dígitos numéricos → aceito.  
  - Classe inválida: <16 dígitos, letras ou caracteres especiais → erro.  

---

### 3. Casos de Teste para o Botão "Reservar"
📌 Conforme requisitos da seção **"Botão Reservar"**:  

- **Positivos**:  
  - Clicar em "Reservar" com dados válidos → exibir pop-up de confirmação `"Carro reservado"`.  
- **Negativos**:  
  - Clicar em "Reservar" sem preencher campos obrigatórios → exibir mensagem de erro.  
  - Clicar em "Reservar" com método de pagamento inválido → exibir mensagem de erro.

---

### 4. Casos de Teste para a Função de Locação de Carro
📌 Conforme requisitos da seção **"Reservar carro"**:  

- **Positivos**:  
  - Reservar um carro válido → confirmar reserva no mapa.  
  - Cancelar viagem → exibir pop-up `"Viagem cancelada"`.  
- **Negativos**:  
  - Reservar carro sem método de pagamento → mensagem de erro.  
  - Cancelar viagem sem reserva ativa → mensagem de erro.  

---

## 📋 Exemplos de Casos de Teste

| ID   | Nome do Caso de Teste                       | Pré-condição                        | Etapas                                                             | Resultado Esperado                           |
|------|----------------------------------------------|-------------------------------------|--------------------------------------------------------------------|----------------------------------------------|
| TC01 | Validar layout da corrida Luxury             | Formulário de reserva aberto         | Verificar ortografia, disposição dos campos e presença do mapa     | Todos os elementos exibidos corretamente     |
| TC02 | Validar pop-up "Carro reservado"             | Dados de reserva válidos preenchidos | Clicar em "Reservar"                                               | Exibir pop-up `"Carro reservado"`            |
| TC03 | Validar método de pagamento inválido         | Formulário aberto                    | Inserir cartão com menos de 16 dígitos e tentar reservar           | Exibir mensagem de erro                      |
| TC04 | Validar botão "Reservar" sem preencher dados | Formulário aberto                    | Clicar em "Reservar" sem preencher campos obrigatórios             | Exibir mensagem de erro                      |
| TC05 | Validar cancelamento de viagem               | Reserva ativa                        | Clicar em "Cancelar" e confirmar no pop-up                         | Exibir mensagem `"Viagem cancelada"`         |

---

## ✅ Entregáveis
- Checklist do layout do formulário de reserva.  
- Checklist da funcionalidade das janelas "Método de pagamento" e "Adicionar cartão".  
- Casos de teste para o botão **"Reservar"**.  
- Casos de teste para a função de **locação de carro**.  

---

👨‍💻 **Projeto desenvolvido durante o Bootcamp de QA da TripleTen.**
