# Google Service Account Setup

## Setup service account
```
# Create service account
gcloud iam service-accounts create googleoauthapp --display-name GoogleOAuthApp
# Export service account key
gcloud iam service-accounts keys create googleoauthapp-serviceacc.key --iam-account googleoauthapp@{PROJECT_ID}.iam.gserviceaccount.com --key-file-type json
```

# Google Datastore

## Grant permissions to service account
```
```