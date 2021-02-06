kiwicommerce:
  kiwicommerce_login_as_customer:
    columns:
      customer_email:
        formatter: email
      admin_username:
        formatter: username
      admin_name:
        formatter: firstname
      ip:
        formatter: ipv4
  kiwicommerce_login_activity:
    columns:
      remote_ip:
        formatter: ipv4
  kiwicommerce_activity:
    columns:
      remote_ip:
        formatter: ipv4
  kiwicommerce_customer_password_log:
    pk: passwordlog_id
    columns:
      customer_email:
        formatter: email
  kiwicommerce_email_log:
    columns:
      sender_email:
        formatter: email
      recipient_email:
        formatter: email
      email_subject:
        formatter: sentence
