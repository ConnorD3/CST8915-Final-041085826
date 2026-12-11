# Cloud-Native Store for Best Buy
### Connor Dickson
### 041085826

---
![Architecture Diagram](./diagram.png)

---

[Video Demonstration](https://youtu.be/QhZZPj7vIZs)

---
## Application Components

| Component | Source Code | Docker Hub Image | GitHub Actions Run |
| --- | --- | --- | --- |
| **Store Page** | [./store-page](https://github.com/ConnorD3/FullStack_Final_WIP/tree/master/store-page) | [connord3/bestbuy-store-page:1.0](https://hub.docker.com/r/connord3/bestbuy-store-page) | [Successful Run](https://github.com/ConnorD3/FullStack_Final_WIP/actions/runs/48689423036/job/149660651823) |
| **Order Producer** | [./order-gen](https://github.com/ConnorD3/FullStack_Final_WIP/tree/master/order-gen) | [connord3/bestbuy-order-producer:1.0](https://hub.docker.com/r/connord3/bestbuy-order-producer) | [Successful Run](https://github.com/ConnorD3/FullStack_Final_WIP/actions/runs/48689423036/job/149660651920) |
| **Product Server** | [./product-serve](https://github.com/ConnorD3/FullStack_Final_WIP/tree/master/product-serve) | [connord3/bestbuy-product-server:1.0](https://hub.docker.com/r/connord3/bestbuy-product-server) | [Successful Run](https://github.com/ConnorD3/FullStack_Final_WIP/actions/runs/48689423036/job/149660651821) |
| **Store Admin Portal** | [./store-admin](https://github.com/ConnorD3/FullStack_Final_WIP/tree/master/store-admin) | [connord3/bestbuy-store-admin:1.0](https://hub.docker.com/r/connord3/bestbuy-store-admin) | [Successful Run](https://github.com/ConnorD3/FullStack_Final_WIP/actions/runs/48689423036/job/149660651424) |
| **Database API** | [./DB-API](https://github.com/ConnorD3/FullStack_Final_WIP/tree/master/DB-API) | [connord3/bestbuy-db-api:1.0](https://hub.docker.com/r/connord3/bestbuy-db-api) | [Successful Run](https://github.com/ConnorD3/FullStack_Final_WIP/actions/runs/48689423036/job/149660651831) |

---
## Pricing & Design

*Pricing estimates gathered from Azure Pricing Calculator*
This estimate includes:
- An AKS Cluster with 2 D family VMs running constantly without added temporary disk storage is approx. $167.90 per month.
- Azure Storage account for holding the product data costs effectively $0 per month.
- The Azure Service Bus, even at 10000 operations per month, produces negligible costs.
- A 1TB Azure SQL Database with only local redundancy, monthly backups of 500GB and Point-in-time restore size of 50GB costs approx. $199.33 per month.
- Total cost are about $467 monthly or $5607 annually.

These prices assumed that 10000 monthly orders would require at least 1TB of storage, with significant backups in case of loss. The AKS cluster has the minimum amount of compute for hosting at least one instance of the application, though costs will likely increase with higher traffic and greatly scaling. Using AKS is ideal for the deployment of this application as when traffic increases to the store page, the application will need to scale to meet that. The store page service is necessary to allow customers to view inventory and place orders, then the order-producer takes the customer's cart from the store and passes it to the Azure service bus message queue. This Azure service ensures the messages are delivered at least once and prevents the order consumer from being overwhelmed. The database API service was created to act as a decoupling service so that other services arent too tightly coupled. The DB API handles message consumption and inserting the order data from the message into the Azure SQL Database, it pulls metrics and order status requested by the Administrator portal, and also takes new product data to update the database and product data storage. The Azure storage account holds product data essential for the store page in an isolated service, removing the risk of exposing sensitive order data from the database directly to the public internet. The admin portal displays metrics that inform management about products sold and revenue, it allows employees to update pending orders after they have fulfilled them and new products can be added to the store page and database as well.

---
## Deployment
To deploy to AKS: 
1. Clone the manifest folder Deployment Files/
2. Set up Azure Service Bus, SQL Database, AKS Cluster and Storage Account with container
3. Create .env files for each service that requires environment variables(This includes azure variables such as connection strings, namespaces, container name, queue name, DB authentication, etc)
4. Use the .env to push secrets directly to the AKS cluster using this command for each service: kubectl create secret generic <service-secret> --from-env-file=<./filepath>.env
5. Run command 'kubectl apply -f Deployment Files/' in the terminal connected to your AKS cluster, this will pull images and deploy the services

---
### AI Disclosure
Algonquin Pet store application was used as a guide for architecture choices.
Google AI mode was used to assist in coding services, as well as troubleshooting and providing some deployment input.
