`config/magento2/dotmailer.yaml`

```
dotmailer:
  email_abandoned_cart:
    pk: id
    columns:
      email:
        formatter: email
  email_contact:
    pk: email_contact_id
    columns:
      email:
        formatter: email
  email_automation:
    pk: id
    columns:
      email:
        formatter: email
  email_campaign:
    pk: id
    columns:
      email:
        formatter: email
      message:
        formatter: sentence
  email_contact_consent:
    pk: id
    columns:
      consent_ip:
        formatter: ipv4
      consent_user_agent:
        formatter:
          name: fixed
          value: "User Agent"
```