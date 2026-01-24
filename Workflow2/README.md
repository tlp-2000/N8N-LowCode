
---

## 📄 README — PROJETO 2 (CAPSTONE)

```md
# Projeto 2 — API Inteligente de Leads (Capstone)

## Descrição
Projeto capstone que simula uma **API de leads inteligente**, construída com n8n, integrando validação, enriquecimento de dados, regras de negócio e tratamento de erros.

O desenvolvimento contou com **IA Generativa (ChatGPT)** como **copiloto técnico**, auxiliando no desenho do fluxo, revisão da arquitetura e boas práticas, enquanto a implementação e decisões finais foram realizadas pelo autor.

## Arquitetura do Workflow

Webhook  
→ Normalização de dados  
→ Validação  
→ Enriquecimento via API externa  
→ Decisão de negócio  
→ Integração externa (CRM mock)  
→ Resposta HTTP  


## Payload esperado
```json
{
  "nome": "Michael",
  "email": "michael@email.com",
  "origem": "site"
}
