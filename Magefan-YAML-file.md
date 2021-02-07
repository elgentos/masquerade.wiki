`config/magento2/magefan.yaml`

For `magefan/module-blog`

```
magefan:
  magefan_blog_comment:
    pk: comment_id
    columns:
      author_nickname:
        formatter: userName
      author_email:
        formatter: email
      text:
        formatter: paragraph
```