# RIWI Sport - Sales and Customer Behavior Analysis

## 1. Project Overview

This project provides a comprehensive analysis of RIWI Sport's sales and customer data. The primary objective is to measure and understand customer and sales behavior to guide strategic business decisions, optimize commercial actions by category and city, and foster a data-driven culture within the organization.

The analysis is conducted through a Jupyter Notebook (`analisis_RIWI_Sport_Breiner-Barrios.ipynb`) that connects to a PostgreSQL database, processes the data, and generates key aggregations to reveal actionable insights.

## 2. Features

*   **Database Integration:** Securely connects to the company's PostgreSQL database to fetch real-time data.
*   **Data Enrichment:** Integrates data from multiple tables (`order_item`, `order`, `product`, `category`, `customer`, `address`) to create a unified and comprehensive sales dataset.
*   **Multi-dimensional Aggregation:** Provides detailed aggregations of sales data across four key dimensions:
    *   City
    *   Product Category
    *   Individual Product
    *   Customer
*   **Actionable Insights:** The notebook is structured to not only present data but also to facilitate the extraction of strategic insights regarding customer behavior, product performance, and geographic sales patterns.

## 3. Dataset

The analysis is based on the `RiwiSport` PostgreSQL database, which includes the following key tables:
*   `order_item`: Detailed information about each item within an order.
*   `order`: General information about each order.
*   `product`: Information about the products sold.
*   `category`: Product categories.
*   `customer`: Customer information.
*   `address`: Customer address details, including city.

The database schema and sample data are provided in the `database/RiwiSport.sql` file.

## 4. Getting Started

Follow these instructions to set up and run the project on your local machine.

### Prerequisites

*   Python 3.x
*   PostgreSQL

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/Breiner-Barrios/riwi_sport_analisys.git
    cd riwi_sport_analisys
    ```

2.  **Create a virtual environment and activate it:**
    ```bash
    python -m venv .venv
    source .venv/bin/activate
    ```

3.  **Install the required dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Set up the database:**
    *   Ensure you have PostgreSQL installed and running.
    *   Create a new database (e.g., `riwi_sport`).
    *   Import the database schema and data using the `database/RiwiSport.sql` file. For example, using `psql`:
        ```bash
        psql -U your_username -d riwi_sport -f database/RiwiSport.sql
        ```

### Configuration

1.  **Create a `.env` file** in the root of the project by copying the `.env.example` file:
    ```bash
    cp .env.example .env
    ```

2.  **Edit the `.env` file** with your PostgreSQL database connection details:
    ```
    DATABASE_URL="postgresql://your_username:your_password@localhost:5432/riwi_sport"
    ```

## 5. Usage

1.  **Launch the Jupyter Notebook:**
    ```bash
    jupyter notebook
    ```

2.  **Open the notebook:**
    Open the `analisis_RIWI_Sport_Breiner-Barrios.ipynb` or `analisis_RIWI_Sport_Breiner-Barrios.ipynb` file in your browser.

3.  **Run the cells:**
    Execute the cells in the notebook sequentially to perform the analysis. The notebook is structured to guide you through the process, from data loading and enrichment to the final aggregations.

## 6. Key Insights and Recommendations

The analysis performed in this project has yielded several strategic insights:

*   **High-Value Geographic Niches:** Identification of geographic areas with a high concentration of high-value customers, who make large but infrequent purchases.


Based on these insights, the primary recommendation is to redirect part of the mass marketing budget of high-volume cities such as Medellín toward creating shopping experiences or exclusive content for the niche of customers with a high average order value (e.g., Bello), in order to maximize the retention and lifetime value of these more profitable customers.
