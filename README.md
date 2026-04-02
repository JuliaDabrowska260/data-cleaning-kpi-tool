# data-cleaning-kpi-tool
# clean messy Excel data, calculate KPIs, export ready-to-use dataset

import pandas as pd

class DataProcessor:
    def __init__(self, file_path):
        self.df = pd.read_excel(file_path)

    def clean_data(self):
        # Remove duplicates
        self.df = self.df.drop_duplicates()

        # Handle missing values
        self.df = self.df.fillna({
            'Sales': 0,
            'Region': 'Unknown'
        })

        # Standardize column names
        self.df.columns = self.df.columns.str.strip().str.lower()

        return self.df

    def calculate_kpis(self):
        kpis = {}

        # Total sales
        kpis['total_sales'] = self.df['sales'].sum()

        # Average sales
        kpis['avg_sales'] = self.df['sales'].mean()

        # Sales by region
        kpis['sales_by_region'] = self.df.groupby('region')['sales'].sum().to_dict()

        return kpis

    def export_clean_data(self, output_path):
        self.df.to_excel(output_path, index=False)


if __name__ == "__main__":
    processor = DataProcessor("sales_data.xlsx")
    
    df_clean = processor.clean_data()
    kpis = processor.calculate_kpis()

    print("KPI Summary:")
    for key, value in kpis.items():
        print(f"{key}: {value}")

    processor.export_clean_data("cleaned_sales_data.xlsx")
