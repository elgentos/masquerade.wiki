`config/magento2/mageplaza.yaml`

For `mageplaza/magento-2-blog-extension` and `mageplaza/module-smtp`

```
mageplaza:
    mageplaza_blog_comment:
        columns:
            user_email:
                formatter: email
    mageplaza_smtp_log:
      pk: id
      columns:
        email_content:
          formatter: sentence
        recipient:
          formatter: email
```