# Profit & Loss Calendar

# What it does

This is a desktop app coded in Python using the Tkinter library that helps traders track their daily profit and loss on a calendar.

- Calendar desktop app
- Use the month and year title to jump directly to any month
- Navigate one month at a time with the arrow buttons or Left/Right keys
- Click on any date to enter the days profit or loss (positive or negative)
- Add a ticker, comma-separated tags, and a note to each date; dates with details show an asterisk
- Use the bottom-right Trade button to enter a stock or common crypto ticker/name and open its Robinhood page, or open a ticker's TradingView chart from the date editor
- View the high-resolution P&L graph beside the calendar, with readable date ticks, theme-aware styling, and equity-curve/daily plus month/all-time views
- Each box that has a value will either be colored in with green or red
  - Green = Profits
  - Red = Losses
  - Gray = no p&l logged
- Displays trading stats above the calendar; switch between the selected month and all-time stats
 - Data is saved to local pnl_data.json file
   
# Requirements

- Python 3.x (Tkinter is included with standard python installs)
- No external packages
