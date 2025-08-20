# tanul-import psycopg2
from psycopg2 import sql
import streamlit as st

class FinancialDB:
    """
    Manages all database operations for the financial tracker.
    Uses psycopg2 for PostgreSQL connectivity.
    """
    def __init__(self):
        self.conn = None
        self.cursor = None
        self.connect()
        self.create_table()

    def connect(self):
        """Establishes a connection to the PostgreSQL database."""
        try:
            # The database connection details should be configured by the user.
            # It's recommended to use st.secrets for production apps.
            # Example: db_name = st.secrets["db_name"]
            db_params = {
                "dbname": "finance",
                "user": "postgres",
                "password": "star2241224",
                "host": "localhost",
                "port": "5432"
            }
            self.conn = psycopg2.connect(**db_params)
            self.cursor = self.conn.cursor()
            st.success("Successfully connected to the database!")
        except psycopg2.OperationalError as e:
            st.error(f"Error connecting to the database: {e}")
            self.conn = None

    def create_table(self):
        """Creates the 'transactions' table if it doesn't already exist."""
        if not self.conn:
            return
        
        create_table_query = """
        CREATE TABLE IF NOT EXISTS transactions (
            transaction_id VARCHAR(255) PRIMARY KEY,
            transaction_date DATE NOT NULL,
            description TEXT,
            amount DECIMAL(10, 2) NOT NULL,
            type VARCHAR(20) -- 'Revenue' or 'Expense'
        );
        """
        try:
            self.cursor.execute(create_table_query)
            self.conn.commit()
        except psycopg2.DatabaseError as e:
            self.conn.rollback()
            st.error(f"Error creating table: {e}")

    def add_transaction(self, transaction_id, transaction_date, description, amount, transaction_type):
        """
        Inserts a new transaction record into the database (Create operation).
        
        Args:
            transaction_id (str): A unique ID for the transaction.
            transaction_date (str): The date of the transaction.
            description (str): A description of the transaction.
            amount (float): The amount of the transaction.
            transaction_type (str): The type of transaction ('Revenue' or 'Expense').
        """
        if not self.conn:
            return
        
        insert_query = sql.SQL("""
        INSERT INTO transactions (transaction_id, transaction_date, description, amount, type)
        VALUES (%s, %s, %s, %s, %s)
        """)
        try:
            self.cursor.execute(insert_query, (transaction_id, transaction_date, description, amount, transaction_type))
            self.conn.commit()
            st.success("Transaction added successfully!")
        except psycopg2.DatabaseError as e:
            self.conn.rollback()
            st.error(f"Error adding transaction: {e}")

    def get_all_transactions(self):
        """
        Fetches all transaction records from the database (Read operation).
        
        Returns:
            list: A list of dictionaries, where each dictionary represents a row.
        """
        if not self.conn:
            return []

        select_query = "SELECT * FROM transactions"
        try:
            self.cursor.execute(select_query)
            rows = self.cursor.fetchall()
            # Get column names from cursor description
            columns = [desc[0] for desc in self.cursor.description]
            # Convert rows to a list of dictionaries
            return [dict(zip(columns, row)) for row in rows]
        except psycopg2.DatabaseError as e:
            st.error(f"Error fetching transactions: {e}")
            return []

    def get_filtered_transactions(self, transaction_type):
        """
        Fetches transactions filtered by type (Read with filter operation).
        
        Args:
            transaction_type (str): The type to filter by ('Revenue' or 'Expense').
        
        Returns:
            list: A list of dictionaries.
        """
        if not self.conn:
            return []
            
        select_query = "SELECT * FROM transactions WHERE type = %s"
        try:
            self.cursor.execute(select_query, (transaction_type,))
            rows = self.cursor.fetchall()
            columns = [desc[0] for desc in self.cursor.description]
            return [dict(zip(columns, row)) for row in rows]
        except psycopg2.DatabaseError as e:
            st.error(f"Error filtering transactions: {e}")
            return []

    def get_aggregations(self):
        """
        Calculates total count, total revenue, and total expenses (Aggregation operation).
        
        Returns:
            tuple: A tuple containing (total_count, total_revenue, total_expense).
        """
        if not self.conn:
            return 0, 0, 0

        try:
            # Use separate queries for clarity and robustness
            self.cursor.execute("SELECT COUNT(*) FROM transactions")
            total_count = self.cursor.fetchone()[0]

            self.cursor.execute("SELECT COALESCE(SUM(amount), 0) FROM transactions WHERE type = 'Revenue'")
            total_revenue = self.cursor.fetchone()[0]

            self.cursor.execute("SELECT COALESCE(SUM(amount), 0) FROM transactions WHERE type = 'Expense'")
            total_expense = self.cursor.fetchone()[0]

            return total_count, total_revenue, total_expense
        except psycopg2.DatabaseError as e:
            st.error(f"Error calculating aggregations: {e}")
            return 0, 0, 0

    def get_net_income(self):
        """
        Calculates the net income (SUM(Revenue) - SUM(Expense)) (Business Insight).
        
        Returns:
            float: The calculated net income.
        """
        if not self.conn:
            return 0.0

        try:
            # Use a single query for efficiency
            self.cursor.execute("""
            SELECT 
                COALESCE(SUM(CASE WHEN type = 'Revenue' THEN amount ELSE 0 END), 0) - 
                COALESCE(SUM(CASE WHEN type = 'Expense' THEN amount ELSE 0 END), 0)
            FROM transactions
            """)
            net_income = self.cursor.fetchone()[0]
            return net_income
        except psycopg2.DatabaseError as e:
            st.error(f"Error calculating net income: {e}")
            return 0.0
            
    def close(self):
        """Closes the database connection."""
        if self.conn:
            self.conn.close()
            st.info("Database connection closed.")
