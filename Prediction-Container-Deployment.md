# Prediction Container Deployment

## Overview
This page documents the prediction endpoint container added to the Avatar Kubernetes deployment as part of PR #308 to address issue #36.

## Components Added
- Prediction container running on port 5000
- Nginx ConfigMap for reverse proxy routing  
- Updated k8s.yaml with container and volume configurations

## Container Details
- **Image**: docker.io/jdknuds/prediction:latest
- **Port**: 5000
- **Name**: prediction-pod
- **Endpoints**:
  - `/eegrandomforestprediction` (POST) - Submit EEG data for prediction
  - `/lastprediction` (GET) - Retrieve most recent prediction

## Deployment Instructions
1. Apply the ConfigMap first: `kubectl apply -f nginx-configmap.yaml`
2. Apply the main pod: `kubectl apply -f k8s.yaml`
3. Verify containers are running: `kubectl get pods`

## Architecture
The nginx container acts as a reverse proxy, routing:
- Default traffic (/) → Jupyter service (port 8888)
- Prediction requests → Prediction service (port 5000)

## Files Modified
- `server/devops/deployment/k8s.yaml` - Added prediction container and nginx volume mount
- `server/devops/deployment/nginx-configmap.yaml` - New ConfigMap for nginx configuration
- `server/devops/nginx/nginx.conf` - Nginx reverse proxy configuration

## Related
- Pull Request: #308
- Original Issue: #36