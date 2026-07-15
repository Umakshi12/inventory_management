# Inventory Management System

A robust and scalable Inventory Management System to track products, manage stock levels, and streamline operations.

## Features

- **Product Management:** Add, update, and remove products.
- **Stock Tracking:** Monitor inventory levels in real-time.
- **Reporting:** Generate insights on stock movement and low inventory.
- **User Roles:** Secure access for administrators and staff.

## Getting Started

### Prerequisites
- Docker and Docker Compose installed on your system.

### Installation

1. **Start the Environment**
   Run the following command in the project root to start PostgreSQL and n8n:
   ```bash
   docker-compose up -d
   ```

2. **Access n8n**
   - Open your browser and navigate to `http://localhost:5678`
   - Use the default credentials (Username: `admin`, Password: `password`) to log in.

3. **Import Workflows**
   - In n8n, click on **Workflows** -> **Add Workflow** -> **Import from File**.
   - Select the JSON files located in the `workflows/` directory.
   - Configure the PostgreSQL credentials in the imported nodes to match the database settings.

### Database Details
- **Database:** `n8n`
- **User:** `n8n`
- **Password:** `password`
- **Port:** `5432`
