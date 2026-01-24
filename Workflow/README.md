# Projeto 1 — API de Leads com n8n

## Descrição
Este projeto implementa uma **API de leads** utilizando n8n como motor de automação e orquestração.

O workflow recebe dados via Webhook, realiza validações básicas, integra com uma API externa e retorna respostas HTTP apropriadas.

Durante o desenvolvimento, **IA Generativa (ChatGPT)** foi utilizada como **copiloto técnico** para apoio em decisões arquiteturais e boas práticas de automação.

## Arquitetura do Workflow

Webhook  
→ Normalização de dados  
→ Validação  
→ Integração com API externa  
→ Resposta HTTP  

## Payload esperado
```json
{
  "nome": "Ana",
  "email": "ana@email.com",
  "origem": "site"
}
