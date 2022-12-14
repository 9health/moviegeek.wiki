# 1. Azure Docker Search

## 1.1 Keywords

Search with this keyword on Google: `Azure docker`

https://www.google.com/search?q=Azure+docker&client=safari

## 1.2 Results

1. https://azure.microsoft.com/products/kubernetes-service/docker/
2. https://azure.microsoft.com/products/container-apps/
3. https://learn.microsoft.com/azure/docker/
4. https://learn.microsoft.com/samples/azure/azure-quickstart-templates/docker-simple-on-ubuntu/
5. https://learn.microsoft.com/azure/app-service/tutorial-python-postgresql-app
6. https://learn.microsoft.com/en-us/azure/app-service/app-service-web-tutorial-custom-domain

Sorry, the author forgot how to find the second page.

Maybe the author find it in the [Azure Free Services](https://azure.microsoft.com/free/free-account-faq/#free-services) because.searching `docker` keyword doesn't return anything [Azure Free Services](https://azure.microsoft.com/free/free-account-faq/#free-services) page !!!

# 2. Azure Pricing Study

## 2.1 Cause

To optimize cost, the author wants to check how much does it take to deploy a docker/container?

The author has experience with Azure Free Services by using $200 in first 30 days to use free Azure Windows VM to learn `.NET`. In addition, the author found a way to create a real free Azure VMs with $0 cost in 12 months!

## 2.2 Pricing

Search with this keyword on Google: `Azure free`

## 2.3 Results

1. https://azure.microsoft.com/pricing/free-services/
2. https://azure.microsoft.com/free/free-account-faq/

# 3. First Analysis

## 3.1 Pricing

From the [first page](https://azure.microsoft.com/pricing/free-services/), in pricing results there are 2 group of free services

- 12-month free Azure services
- Always free Azure services

The [second page](https://azure.microsoft.com/free/free-account-faq/) lists the details number with each service.

Azure service | Description | Type | Free monthly amount | Free period
-- | -- | -- | -- | --
[Container Apps](https://azure.microsoft.com/products/container-apps/) | Build and deploy modern apps and microservices using serverless containers. | Containers | 180,000 vCPU seconds, 360,000 GiB seconds, and 2 million requests | Always
[Container Registry](https://azure.microsoft.com/products/container-registry/) | Store and manage container images across all types of Azure deployments. | Containers | 1 Standard tier registry with 100 GB storage and 10 webhooks | 12 months
[App Service](https://azure.microsoft.com/en-us/products/app-service/) | Quickly create powerful apps for any platform or device using your choice of tools including Node.js and PHP. | Compute | 10 web, mobile, or API apps with 1 GB storage 1 hour per day | Always

## 3.2 Deploy docker on Azure

After looking [fourth](https://learn.microsoft.com/samples/azure/azure-quickstart-templates/docker-simple-on-ubuntu/) and [fifth](https://learn.microsoft.com/azure/app-service/tutorial-python-postgresql-app) pages in Azure docker search results, the author found that this tutorial used these two Azure services:
- [Azure App Service](https://learn.microsoft.com/azure/app-service/overview#app-service-on-linux)
- [Azure Database for PostgreSQL](https://learn.microsoft.com/azure/postgresql/)
- GitHub repository to do CI/CD

Why is docker deployment on Windows very easy but it is really complicated in this tutorial? _**Let's find another tutorial about Azure container**_.

# 4. Azure Container Search

## 4.1 Search Results

1. https://azure.microsoft.com/products/container-apps/
2. https://learn.microsoft.com/azure/container-apps/
3. https://learn.microsoft.com/azure/container-apps/overview
4. https://learn.microsoft.com/azure/container-apps/get-started
5. https://learn.microsoft.com/azure/container-apps/communicate-between-microservices

## 4.2 Free training from Microsoft

1. [Build a containerized web application with Docker](https://go.microsoft.com/fwlink/?linkid=2105288)
2. [Build and store container images with Azure Container Registry](https://go.microsoft.com/fwlink/?linkid=2105088)
3. [Run Docker containers with Azure Container Instances](https://go.microsoft.com/fwlink/?linkid=2105292)

# 5. Second Analysis

By looking the Azure container deployment tutorials in these above link, it is also quite complicated...

However, it doesn't require Azure App Service or Azure Database. This looks good!!!

# 6. Compare Azure App Service and Azure Container Service

## 6.1 Search Results

1. https://stackshare.io/stackups/azure-app-service-vs-azure-container-service
2. https://medium.com/microsoftazure/app-services-aci-container-apps-aks-which-one-is-right-for-my-app-e77fc3501fe. Click [here](http://webcache.googleusercontent.com/search?client=safari&rls=en&q=cache%3Ahttps%3A%2F%2Fmedium.com%2Fmicrosoftazure%2Fapp-services-aci-container-apps-aks-which-one-is-right-for-my-app-e77fc3501fe&ie=UTF-8&oe=UTF-8) to view cached version.

# 7. Third Analysis

In the [second link](https://medium.com/microsoftazure/app-services-aci-container-apps-aks-which-one-is-right-for-my-app-e77fc3501fe) on medium page, this is really a good summary.

# 8. Conclusion

By doing studies Azure App Service, Azure Container Service, the author believes that Azure Container Service is better though it is quite complicated (required many steps).

