`config/magento2/amasty.yaml`

```
Amasty_HidePrice
```

```
amasty:
  amasty_gdpr_consent_log:
    pk: id
    columns:
      logged_email:
        formatter: email
  amasty_groupcat_request:
    columns:
      name:
        formatter: name
      email:
        formatter: email
      phone:
        formatter: phoneNumber
      comment:
        formatter: sentence
      message_text:
        formatter: sentence
  amasty_hideprice_request:
    columns:
      name:
        formatter: name
      email:
        formatter: email
      phone:
        formatter: phoneNumber
      comment:
        formatter: sentence
      message_text:
        formatter: sentence
  amasty_amrma_request:
    pk: id
    columns:
      email:
        formatter: email
      customer_firstname:
        formatter: firstName
      customer_lastname:
        formatter: lastName
      notes:
        formatter: paragraph
  am_customform_answer:
    pk: answer_id
    columns:
      ip:
        formatter: ipv4
```