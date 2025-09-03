# SecLearn Vercel Deployment Guide

This guide provides step-by-step instructions on how to deploy the SecLearn application to Vercel. The project has been structured to leverage Vercel's serverless functions for the backend API and serve the frontend static files.

## Project Structure for Vercel

The `seclearn-vercel` directory is organized as follows:

-   **`/public`**: Contains all static frontend files (HTML, CSS, JavaScript, images). Vercel will automatically serve these files.
-   **`/api`**: Contains Node.js files that will be deployed as Vercel Serverless Functions. Each `.js` file in this directory (or its subdirectories) corresponds to an API endpoint.
    -   `api/visit.js`: Handles recording anonymous visit data.
    -   `api/admin/login.js`: Handles admin login and initial admin settings creation.
    -   `api/admin/analytics.js`: Provides analytics data for the admin dashboard.
    -   `api/courses.js`: Handles fetching course data for the frontend.
    -   `api/admin/courses.js`: Handles CRUD operations for courses in the admin dashboard.
-   **`package.json`**: Defines project metadata and dependencies for both frontend (if any build steps were needed) and backend serverless functions.
-   **`vercel.json`**: The Vercel configuration file that tells Vercel how to build and deploy your project, including routing for API endpoints and static assets.

## Prerequisites

Before you begin, ensure you have the following:

1.  **Vercel Account**: If you don't have one, sign up at [vercel.com](https://vercel.com/).
2.  **Vercel CLI (Optional but Recommended)**: Install the Vercel command-line interface globally:
    ```bash
    npm install -g vercel
    ```
3.  **MongoDB Atlas Database**: You need a MongoDB Atlas cluster for your database. Ensure you have:
    -   A database user with read and write access (e.g., `titilayoafolabi999`).
    -   Network Access configured to allow connections from Vercel's IP addresses (or from anywhere `0.0.0.0/0` for testing, though less secure).

## Deployment Steps

There are two primary ways to deploy to Vercel: via Git integration (recommended for continuous deployment) or via Vercel CLI.

### Option 1: Deploying with Git (Recommended)

This method allows for automatic deployments whenever you push changes to your Git repository (GitHub, GitLab, Bitbucket).

1.  **Create a Git Repository**: Initialize a Git repository in your `seclearn-vercel` project directory and push your code to a new repository on GitHub, GitLab, or Bitbucket.
    ```bash
    cd /home/ubuntu/seclearn-vercel
    git init
    git add .
    git commit -m "Initial SecLearn project for Vercel"
    git branch -M main
    git remote add origin <YOUR_REPOSITORY_URL>
    git push -u origin main
    ```
    *(Note: You will need to replace `<YOUR_REPOSITORY_URL>` with the actual URL of your new repository.)*

2.  **Import Project to Vercel**: Go to your Vercel dashboard, click 



    `Add New...` -> `Project`, and select your Git repository. Follow the prompts to import the project.

3.  **Configure Project**: During the import process, Vercel will automatically detect that it's a Node.js project. You will need to configure the following:
    -   **Root Directory**: Ensure this is set to `/` (the root of your repository where `vercel.json` is located).
    -   **Build Command**: `npm run build` (or leave empty if no specific build step is needed for static files).
    -   **Output Directory**: `public` (where your static frontend files are located).

4.  **Set Environment Variables**: This is crucial for your backend to connect to MongoDB and for session management. In the Vercel project settings, go to `Settings` -> `Environment Variables` and add the following:
    -   `MONGODB_URI`: Your MongoDB Atlas connection string. **Remember to replace `<db_password>` with your actual password and ensure your IP is whitelisted.**
        Example: `mongodb+srv://titilayoafolabi999:YOUR_ACTUAL_PASSWORD@chatbot.jul9z5a.mongodb.net/?retryWrites=true&w=majority&appName=CHATBOT`
    -   `SESSION_SECRET`: A long, random string of characters. This is used to sign the session ID cookie. Generate a strong, unique secret (e.g., using an online password generator).

5.  **Deploy**: Once configured, click `Deploy`. Vercel will build and deploy your application. After a successful deployment, you will get a unique URL for your project.

### Option 2: Deploying with Vercel CLI

This method is useful for quick deployments or for deploying directly from your local machine without Git integration.

1.  **Navigate to Project Directory**: Open your terminal and navigate to the `seclearn-vercel` directory.
    ```bash
    cd /home/ubuntu/seclearn-vercel
    ```

2.  **Login to Vercel CLI**: If you haven't already, log in to your Vercel account via the CLI:
    ```bash
    vercel login
    ```
    Follow the prompts to authenticate.

3.  **Deploy**: Run the deploy command. Vercel will detect your `vercel.json` and deploy accordingly.
    ```bash
    vercel
    ```
    -   It will ask you to link to an existing project or create a new one. Choose `Y` to create a new one.
    -   It will ask for the project name (e.g., `seclearn`).
    -   It will ask if you want to override the `Root Directory`. Press `Enter` to accept the default (`./`).

4.  **Set Environment Variables**: After the initial deployment, you will need to set the environment variables. You can do this via the Vercel dashboard (as described in Option 1, Step 4) or via the CLI:
    ```bash
    vercel env add MONGODB_URI
    # Paste your MongoDB URI when prompted
    vercel env add SESSION_SECRET
    # Paste your session secret when prompted
    ```
    *(Note: These variables will be applied to subsequent deployments. For the current deployment, you might need to redeploy after setting them.)*

5.  **Redeploy (if needed)**: If you set environment variables after the initial deployment, run `vercel --prod` to deploy with the new variables.

## Post-Deployment

-   **Access Your Application**: Once deployed, Vercel will provide you with a URL (e.g., `https://seclearn-your-project-name.vercel.app`).
-   **Admin Access**: The admin dashboard will be accessible at `YOUR_VERCEL_URL/admin-dashboard.html` and the login page at `YOUR_VERCEL_URL/login.html`.
-   **MongoDB Connection**: Ensure your MongoDB Atlas cluster is accessible from Vercel. If you encounter connection issues, double-check your Network Access settings in MongoDB Atlas.

## Important Considerations

-   **Security**: Always use strong, unique passwords and secrets. For production, consider more robust authentication methods.
-   **Scalability**: Vercel serverless functions scale automatically, handling traffic spikes efficiently.
-   **Cost**: Vercel offers a generous free tier, but review their pricing for higher usage.
-   **Continuous Integration/Deployment (CI/CD)**: With Git integration, any push to your main branch will trigger a new deployment, ensuring your live site is always up-to-date.

This guide should help you successfully deploy your SecLearn application to Vercel. If you encounter any issues, refer to the Vercel documentation or seek support.

