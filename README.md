  # Welcome to your Lovable project

## Project info

**URL**: https://lovable.dev/projects/e78304d2-dcbb-4644-a748-c2f97b575a0c

## How can I edit this code?

There are several ways of editing your application.

**Use Lovable**

Simply visit the [Lovable Project](https://lovable.dev/projects/e78304d2-dcbb-4644-a748-c2f97b575a0c) and start prompting.

Changes made via Lovable will be committed automatically to this repo.

**Use your preferred IDE**

If you want to work locally using your own IDE, you can clone this repo and push changes. Pushed changes will also be reflected in Lovable.

The only requirement is having Node.js & npm installed - [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating)

Follow these steps:

```sh
# Step 1: Clone the repository using the project's Git URL.
git clone <YOUR_GIT_URL>

# Step 2: Navigate to the project directory.
cd <YOUR_PROJECT_NAME>

# Step 3: Install the necessary dependencies.
npm i

# Step 4: Start the development server with auto-reloading and an instant preview.
npm run dev
```

**Edit a file directly in GitHub**

- Navigate to the desired file(s).
- Click the "Edit" button (pencil icon) at the top right of the file view.
- Make your changes and commit the changes.

**Use GitHub Codespaces**

- Navigate to the main page of your repository.
- Click on the "Code" button (green button) near the top right.
- Select the "Codespaces" tab.
- Click on "New codespace" to launch a new Codespace environment.
- Edit files directly within the Codespace and commit and push your changes once you're done.

## What technologies are used for this project?

This project is built with:

- Vite
- TypeScript
- React
- shadcn-ui
- Tailwind CSS

## How can I deploy this project?

Simply open [Lovable](https://lovable.dev/projects/e78304d2-dcbb-4644-a748-c2f97b575a0c) and click on Share -> Publish.

## Can I connect a custom domain to my Lovable project?

Yes, you can!

To connect a domain, navigate to Project > Settings > Domains and click Connect Domain.

73: Read more here: [Setting up a custom domain](https://docs.lovable.dev/features/custom-domain#custom-domain)

## Kubernetes Deployment Guide (Minikube / Kind)

### Prerequisites
- Docker installed
- Minikube or Kind installed
- kubectl installed
- Ngrok installed (for tunneling)

### Steps

#### 1. Build and Load Docker Image
**Build the image:**
```bash
docker build -t pet-app:latest .
```

**Load into Cluster:**
- For **Minikube**:
  ```bash
  minikube image load pet-app:latest
  ```
- For **Kind**:
  ```bash
  kind load docker-image pet-app:latest --name pet-app-cluster
  ```

#### 2. Deploy to Kubernetes
Apply the configuration files:
```bash
kubectl apply -f k8s/
```
*Note: This will create the Deployment, Service, HPA, and Secrets.*

#### 3. Verify Deployment
Check the status of your pods and services:
```bash
kubectl get pods
kubectl get svc
kubectl get hpa
```

#### 4. Expose Application (Ngrok)
**Tunnel 1: Web Application**
In one terminal:
```bash
# Forward the NodePort service to a local port
kubectl port-forward service/pet-app-service 30080:80
```
In another terminal:
```bash
ngrok http 30080
```
Copy the provided HTTPS URL.

**Tunnel 2: Kubernetes Dashboard**
Enable the dashboard (if not already):
```bash
minikube dashboard --url
```
Or for manual tunneling:
```bash
kubectl port-forward -n kubernetes-dashboard service/kubernetes-dashboard 8443:443
ngrok http 8443
```

