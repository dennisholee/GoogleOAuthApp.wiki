Create Cloud SQL instance
```
gcloud sql instances create googleoauthapp --database-version MYSQL_5_7 --zone asia-east2-a
gcloud sql databases create user_registration --instance googleoauthapp
```

