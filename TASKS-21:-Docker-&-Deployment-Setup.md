# Docker & Deployment Setup Report

## Objective
The goal of this task is to set up a production-like environment using Docker containers and orchestration. The following steps have been taken:

1. **Dockerizing the Laravel Application**
2. **Setting Up Environment Variables**
3. **Handling Local vs. Production Differences**
4. **Deploying to AWS**

Each step is documented with corresponding screenshots and explanations.

***

## 1. Dockerizing the Laravel Application

A `Dockerfile` and `docker-compose.yml` have been created to set up Laravel, MySQL, and Nginx. Below are the key steps:

- **Created a Dockerfile** to define the Laravel application container.
- **Set up MySQL and Nginx** in the `docker-compose.yml` file.
- **Configured volumes** to persist data.

_Dockerfile_

![Dockerfile](https://github.com/MariaGena/Images/blob/main/task21/Dockerfile.jpg?raw=true)

_docker-compose.yml file_

![docker-compose.yml file](https://github.com/MariaGena/Images/blob/main/task21/docker-compose.yml%20file.jpg?raw=true)

![docker-compose.yml file](https://github.com/MariaGena/Images/blob/main/task21/docker-compose.yml-2.jpg?raw=true)

_nginx_config file_

![nginx_config](https://github.com/MariaGena/Images/blob/main/task21/nginx_config.jpg?raw=true)

_supervisord_config file_

![supervisort_config](https://github.com/MariaGena/Images/blob/main/task21/supervisort_config.jpg?raw=true)

_docker build_

![docker build](https://github.com/MariaGena/Images/blob/main/task21/docker%20build.jpg?raw=true)

_Screenshot: Terminal output showing running containers after using `docker-compose up -d`._  

![Docker Containers Running](path_to_docker_ps_screenshot.png)

![Docker containers running](https://github.com/MariaGena/Images/blob/main/task21/running_containers.jpg?raw=true)

***

## 2. Setting Up Environment Variables

The `.env` file was configured to work seamlessly with Docker environment variables. The key updates include:

- **Mapped `.env` variables** to `docker-compose.yml`.
- **Ensured database credentials** are correctly loaded from the `.env` file.

_Screenshot: Displaying `.env` file with database credentials._  

![Environment Variables](path_to_env_file_screenshot.png)

![env_database_config](https://github.com/MariaGena/Images/blob/main/task21/env_database_config.jpg?raw=true)

***

## 3. Handling Local vs. Production Differences

To handle different environments, separate Docker Compose files were created:

- `docker-compose.dev.yml` – used for local development with debugging enabled.
- `docker-compose.prod.yml` – optimized for production with security and performance improvements.

_Screenshot: Terminal showing different Docker Compose files._ 

![Docker-compose.dev.yml](https://github.com/MariaGena/Images/blob/main/task21/docker-compose.dev.yml%20file%20code.jpg?raw=true)

docker-compose.dev.yml file

![Docker-compose.dev.yml file code](https://github.com/MariaGena/Images/blob/main/task21/docker-compose.dev.yml%20file.jpg?raw=true)

![docker-compose.dev.yml file](https://github.com/MariaGena/Images/blob/main/task21/docker-compose.dev.yml%20file%20code.jpg?raw=true)

docker-compose.prod.yml file

![docker-compose.prod.yml file](https://github.com/MariaGena/Images/blob/main/task21/docker-compose.prod.yml%20file.jpg?raw=true)

![docker-compose.prod.yml file](https://github.com/MariaGena/Images/blob/main/task21/docker-compose.prod.yml%20file%20code.jpg?raw=true)

nginx_dev_config file

![nginx_default_dev_config file](https://github.com/MariaGena/Images/blob/main/task21/nginx_default_dev_config%20file.jpg?raw=true)

nginx_prod_config file

![nginx default prod config file](https://github.com/MariaGena/Images/blob/main/task21/nginx_default_prod_config%20file.jpg?raw=true)

Launching a local development environment

![Launching a local development environment](https://github.com/MariaGena/Images/blob/main/task21/docker-compose%20-f%20docker-compose.dev.yml%20up%20-d%20--build.jpg?raw=true)

![Launching a local development environment](https://github.com/MariaGena/Images/blob/main/task21/docker-compose%20-f%20docker-compose.dev.yml%20up%20-d%20%20--build.jpg?raw=true)

***

## 4. Deploying to AWS

The Laravel application was deployed to an AWS EC2 instance using Docker. The following steps were taken:

1. **Copied the project to the server** using `scp`.
2. **Installed Docker and Docker Compose** on the EC2 instance.
3. **Ran `docker-compose up -d`** to start the application.
4. **Configured security groups** to allow HTTP, HTTPS, and SSH access.
5. **Fixed permission issues** for Laravel storage and cache directories.

_Screenshot: AWS EC2 instance with running containers._  

![AWC EC2 instance with running containers](https://github.com/MariaGena/Images/blob/main/task21/Running%20containers%20on%20server.jpg?raw=true)

_Screenshot: Laravel application running on AWS._  

![Laravel on AWS](https://github.com/MariaGena/Images/blob/main/task21/Laravel%20on%20AWS.jpg?raw=true)

***

## 5. Admin Credentials for the Application on AWS Server

The application is deployed and accessible at:

**URL:** 

http://13.51.156.86:8080/register

http://13.51.156.86:8080/memberships

**Admin Login Credentials:**

- Email (Username): `admin@example.com`
- Password: `password`

These credentials can be used to log in as an administrator and manage the application.


***

## Conclusion

The Laravel application has been successfully containerized and deployed using Docker and AWS EC2. The environment is now more scalable and mirrors a production setup. Key takeaways from this process:

- **Docker provides a consistent environment** for development and production.
- **Environment variables must be handled correctly** to ensure portability.
- **Separate configurations for development and production** help streamline deployments.
- **Deploying to AWS requires setting up security rules and managing permissions properly.**

Further improvements can include using a **CI/CD pipeline** to automate deployments and **adding monitoring tools** for better observability.

_Final Screenshot: Push to GitHub with commit message_

![Successful push to GitHub](https://github.com/MariaGena/Images/blob/main/task21/Successful%20push%20to%20GitHub.jpg?raw=true)
