# Tasks

### Task 1 – Redis Deployment
- Complete the redis-deployment.yaml file.
- Deploy the Redis module using kubectl.
- Ensure Redis runs on the control-plane node.

---

### Task 2 – Data Retrieval Deployment
- Create Kubernetes secrets for AWS credentials.
- Build and push the Data Retrieval image to Docker Hub.
- Complete the data-retrieval-deployment.yaml file.
- Deploy the Data Retrieval module using kubectl.
- Verify the module runs successfully and completes execution.

---

### Task 3 – Forecast Deployment
- Build and push the Forecast image to Docker Hub.
- Complete the forecast-deployment.yaml file.
- Deploy the Forecast module using kubectl.
- Ensure Data Retrieval completes before deploying Forecast.
- Run 7 Forecast pods on worker nodes only.

---

### Task 4 – Grafana Deployment
- Complete the grafana-deployment.yaml file.
- Deploy the Grafana module using kubectl.
- Configure Grafana to connect to Redis and visualize data.

---

### Task 5 – Verification
- Ensure Redis, Data Retrieval, and Grafana run on the control-plane node.
- Ensure only Forecast pods run on worker nodes.
- Capture a screenshot of the Grafana dashboard showing real and forecasted data (with routable IP visible).
- Capture a screenshot of kubectl get all -o wide showing which pods are running on which nodes.

---

### Task 6 – Report Submission
- Prepare a report describing:
- The steps followed to deploy the application on k3s.
- Any issues encountered and how they were resolved.
- The required screenshots listed in Task 5.

---
