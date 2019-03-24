# Google Service Account Setup

## Setup service account
```
# Create service account
gcloud iam service-accounts create googleoauthapp --display-name GoogleOAuthApp
# Export service account key
gcloud iam service-accounts keys create googleoauthapp-serviceacc.key --iam-account googleoauthapp@{PROJECT_ID}.iam.gserviceaccount.com --key-file-type json
```

# Google Datastore

## Create datastore index
```
gcloud datastore indexes create index.yaml
```

## Grant permissions to service account
```
```