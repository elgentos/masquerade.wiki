`config/magento2/aheadworks.yaml`

```
aheadworks/module-reward-points
```

```
aheadworks:
  aw_rp_transaction:
    pk: transaction_id
    columns:
      customer_name:
        formatter: name
      customer_email:
         formatter: email
      comment_to_customer:
         formatter: sentence
      comment_to_customer_placeholder:
         formatter: sentence
      comment_to_admin:
         formatter: comment_to_admin
  rewardpoints_transaction:
     pk: transaction_id
     columns:
       customer_email:
         formatter: email
```