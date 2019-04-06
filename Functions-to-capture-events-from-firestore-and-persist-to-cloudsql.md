Development environment
[https://firebase.google.com/docs/functions/get-started](https://firebase.google.com/docs/functions/get-started)
```
npm install -g firebase-tools
```

Create Cloud SQL instance
```
gcloud sql instances create googleoauthapp --database-version MYSQL_5_7 --zone asia-east2-a
gcloud sql databases create user_registration --instance googleoauthapp
```

Create application database account
```
gcloud sql users create  appacc --instance googleoauthapp --password XXXXX
```

Register firebase listener function
```
gcloud functions deploy user-registration-logger --region asia-east2 --trigger-event=providers/google.firebase.database/eventTypes/ref.create --trigger-resource=firebase --runtime nodejs10
```

GCP Function Deployment
[https://cloud.google.com/functions/docs/calling/realtime-database?hl=th](https://cloud.google.com/functions/docs/calling/realtime-database?hl=th)

gcloud functions deploy user-registration-logger --region asia-east2 --trigger-event=providers/google.firebase.database/eventTypes/ref.create --trigger-resource=${DEVSHELL_PROJECT_ID}/_/instances/googleoauthapp/Refresh/{id} --runtime nodejs10