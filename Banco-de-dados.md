# Convenções de nomenclatura
- Lower camel case (lowerCamelCase)
- ID sempre em maíusculas

## Coleções
### Nomes únicos 
Toda coleção deve possuir um nome único. Exemplo:

**Incorreto:**
- `majorEventID/subscriptions`
- `eventID/subscriptions`

**Correto:**
- `majorEventID/majorEventSubscriptions`
- `eventID/eventSubscriptions`


# null: null

O campo `null` é utilizado para que os dados sejam exibidos no Console do Firestore. Caso ele não existisse, o documento seria oculto, mesmo com subcoleções.