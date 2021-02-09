`config/magento2/webinse.yaml`

```
webinse:
  webinse_customform_submissions:
    pk: entity_id
    columns:
      customer_name:
        formatter: name
      customer_email:
        formatter: email
      form_submissions:
        formatter: paragraph
```