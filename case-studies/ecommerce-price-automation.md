# E-commerce Product Price Automation

**Project Type:** Business Process Automation  
**Industry:** E-commerce / Online Retail  
**Status:** Deployed and used in a real business environment  
**Technologies:** Python, Selenium, WooCommerce REST API

## Project Overview

Developed a Python-based automation solution for an e-commerce store managing approximately **10,000 products across 10 suppliers**.

The system automated the process of retrieving supplier prices, applying configurable pricing rules, and updating product information through the official WooCommerce REST API.

It also synchronized product availability between supplier websites and the WooCommerce store. Products that became unavailable from suppliers were automatically marked as out of stock in the store, and their availability was restored when they became available again during a subsequent check.

## The Business Challenge

Managing prices and product availability across thousands of products from multiple suppliers required repetitive manual work.

The store needed a way to:

- Retrieve current prices from multiple supplier websites.
- Match store products with their corresponding supplier products.
- Apply configurable price adjustments.
- Update product prices through the WooCommerce REST API.
- Identify products that were no longer available from suppliers.
- Synchronize product availability between supplier websites and the store.
- Restore product availability when previously unavailable products became available again.
- Notify the administrator when products could not be found.

Performing these operations manually across approximately 10,000 products would create a substantial operational workload.

## My Role

I was responsible for designing, developing, and delivering the Python automation solution.

My work included:

- Implementing the automated workflow using Python.
- Automating supplier website interactions with Selenium.
- Implementing product lookup based on product categories.
- Retrieving supplier prices and applying administrator-configured pricing rules.
- Integrating with the official WooCommerce REST API to retrieve and update product data.
- Synchronizing product availability between supplier websites and the WooCommerce store.
- Automatically handling product availability changes and generating email notifications.

## Solution & Workflow

The automation followed this workflow:

1. **Manual Initialization**  
   The store administrator manually started the automation program.

2. **Product Retrieval**  
   The program retrieved the active products from the WooCommerce store through the official WooCommerce REST API.

3. **Supplier Matching**  
   Products were processed according to their categories and searched for on the corresponding supplier websites.

4. **Price Extraction**  
   Selenium automated browser interactions to locate matching products and retrieve their current prices.

5. **Pricing Rules**  
   The retrieved prices were adjusted according to the pricing configuration defined by the administrator. The rules supported increasing or decreasing prices.

6. **WooCommerce Price Updates**  
   The resulting prices were automatically applied to the corresponding products through the WooCommerce REST API.

7. **Product Availability Synchronization**  
   During each execution, the system checked product availability on supplier websites. If a product was unavailable, its corresponding WooCommerce product was automatically marked as out of stock. If the product became available again during a subsequent check, its availability in the store was automatically restored.

8. **Email Notifications**  
   Email notifications were sent to the administrator when products could not be found or required attention.

After the initial manual launch, the remaining workflow was executed automatically.

## Key Capabilities

- Automated price retrieval from 10 supplier websites.
- Product processing at a scale of approximately 10,000 store listings.
- Category-based product lookup.
- Configurable price increase and decrease rules.
- Official WooCommerce REST API integration for product data retrieval and updates.
- Automated WooCommerce product price updates.
- Automatic product availability synchronization between suppliers and the store.
- Automatic out-of-stock detection and availability restoration.
- Email notifications for products that could not be found.
- Daily execution initiated by the store administrator.

## Business Impact

The solution replaced a repetitive, multi-step pricing and availability management workflow with an automated process.

Its practical business value included:

- Reducing the need for manual price checking across supplier websites.
- Making it possible to process a large product catalog through a single initiated workflow.
- Applying consistent pricing rules across product updates.
- Keeping store product availability synchronized with supplier availability.
- Automatically restoring product availability when suppliers restocked products.
- Providing administrators with email notifications about products requiring attention.

The system was deployed and used in the actual business environment.

No independently measured figures are available for time savings, pricing accuracy improvements, or financial impact, so no numerical performance claims are made.

## Technical Stack

- **Python:** Automation logic and workflow orchestration.
- **Selenium:** Browser automation and supplier website interaction.
- **WooCommerce REST API:** Product data retrieval, price updates, and availability management.
- **Email:** Administrative notifications.

## Confidentiality

This case study describes the business problem, solution, and my responsibilities without disclosing proprietary source code, customer data, credentials, or confidential infrastructure details.

The implementation was developed for a client and is not included in this public portfolio.