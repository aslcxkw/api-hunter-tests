# API Hunter – Automated Tests

Projeto de automação de testes da API Hunter utilizando Postman.

## 🔍 O que é testado
- Validação de status codes (200, 201, 202, 204)
- Validação de status text (OK, Created, No Content)
- Validação de tempo de resposta (< 2s)
- Tratamento de erros 422
- Testes funcionais e de SLA
- Monitoramento contínuo

## 🧪 Ferramentas
- Postman
- Postman Monitor
- JavaScript (Postman Scripts)

## ▶️ Como executar
1. Importar a collection
2. Importar o environment
3. Configurar a variável `api_key`
4. Executar via Runner ou Monitor

## 📊 Status
- Monitor: HEALTHY
- Região: US (East)
- 0 erros / 0 falhas

## 📌 Observações
O SLA de 2 segundos é validado. Em chamadas externas, violações são registradas como evidência sem reprovar o teste, devido a fatores de rede.

---
Projeto para fins de estudo e portfólio.
