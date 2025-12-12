# dash-app-of-software-engineering-simulation-for-quantium-company
here i created an dash app using code

import dash
from dash import html, dcc
import plotly.express as px
import pandas as pd

# --------------------------------------------------------
# Replace this with your actual sales dataframe.
# Make sure your df has columns: "Date" and "Sales"
# --------------------------------------------------------
# Example structure:
# df = pd.DataFrame({
#     "Date": [...],
#     "Sales": [...]
# })

df["Date"] = pd.to_datetime(df["Date"])
df = df.sort_values("Date")

# Create the line chart
fig = px.line(
    df,
    x="Date",
    y="Sales",
    title="Daily Sales Over Time",
    labels={"Date": "Date", "Sales": "Sales Revenue"},
)

# Add a vertical line for the price increase date
fig.add_vline(
    x=pd.Timestamp("2021-01-15"),
    line_width=2,
    line_dash="dash",
    annotation_text="Pink Morsel Price Increase",
    annotation_position="top right"
)

# --------------------------------------------------------
# Dash App Layout
# --------------------------------------------------------
app = dash.Dash(__name__)

app.layout = html.Div(
    children=[
        html.H1(
            "Soul Foods Sales Visualiser",
            style={"textAlign": "center", "marginBottom": "20px"}
        ),
        dcc.Graph(
            id="sales-line-chart",
            figure=fig
        ),
    ]
)

if __name__ == "__main__":
    app.run_server(debug=True)
