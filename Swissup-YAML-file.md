`config/magento2/swissup.yaml`

```
Swissup_Email
```

```
swissup:
  swissup_email_history:
    pk: entity_id
    columns:
      to:
        formatter: email
      body:
        formatter: paragraph
      subject:
        formatter: sentence
  swissup_checkoutfields_values:
    provider:
      delete: true
```