# Profit & Loss Calendar

A desktop trading journal built in Python using Tkinter. The application helps traders record daily profits and losses, review trading history, and analyze performance without maintaining a separate spreadsheet.

## Features

### Interactive Calendar

- Click any date in the selected month to enter or edit daily profit or loss (P&L).
- Add a ticker symbol, comma-separated tags, and notes. Dates with additional details display an asterisk.
- Color-coded trading results:
  - **Green** = Profit
  - **Red** = Loss
  - **Gray** = No P&L logged or break-even
  - **Blue highlight** = Today's date
- Color intensity increases with the size of the profit or loss.
- Automatically calculated weekly and monthly totals.
- Navigate using the arrow buttons, Left/Right keys, or the month and year selector.
- Use the Today button to return to the current month.
- Automatic light and dark mode detection and resizable calendar text.

### Statistics and Graphs

The application automatically calculates 13 different trading statistics:

- Trading days
- Total P&L
- Win rate
- Average daily P&L
- Average win
- Average loss
- Profit factor
- Best trading day
- Worst trading day
- Current streak
- Longest winning streak
- Longest losing streak
- Max drawdown

Users can switch between monthly and all-time statistics to review their short-term and long-term trading performance.

The application also includes two graph views:

- **Equity Curve:** Displays cumulative profits and losses over time.
- **Daily P&L:** Displays individual daily trading results using a bar graph.

Both the graphs and statistics automatically update whenever trading data is added, edited, or removed.

### Data Management and Protection

- Trading data is automatically saved locally in `pnl_data.json`.
- Undo the last 20 changes during the current session using the Undo button, Ctrl+Z (Windows/Linux), or Cmd+Z (macOS).
- The application asks for confirmation and creates a timestamped backup before clearing a month.
- Data is saved to a temporary file before replacing the original, reducing the risk of incomplete data writes.
- Unreadable data files are backed up automatically, and the user is notified.
- Input validation prevents non-numeric profit and loss entries from being saved.
- Import and export trading history using CSV files, including dates, P&L, tickers, tags, and notes.
- No account or brokerage connection is required to maintain the trading journal.

### Robinhood and TradingView

- Use the Trade button to enter a ticker symbol and open the corresponding stock or supported cryptocurrency on Robinhood.
- Common cryptocurrency names and ticker symbols, such as Bitcoin, Ethereum, and Solana, are recognized automatically.
- Open a ticker's TradingView chart directly from the day details window.
- Built-in error handling notifies users if a ticker is missing or the browser cannot be opened.

External websites open in the user's default browser and require an internet connection. Trades are not executed directly inside the application.

## Requirements

- Python 3.x
- Tkinter (included with most standard Python installations)
- Matplotlib (performance graphs and data visualization)
- darkdetect (automatic light and dark mode detection)

Some Linux distributions may require Tkinter to be installed separately.

## Installation

Download the project and open a terminal in the project directory.

Install the required external Python packages:

```bash
python -m pip install matplotlib darkdetect
```

## Running the Application

Once the required packages are installed, run:

```bash
python pnnl.py
```

If your system uses `python3` instead of `python`, use:

```bash
python3 -m pip install matplotlib darkdetect
python3 pnnl.py
```

The application will automatically create the `pnl_data.json` file when trading data is first saved.

## How to Use

1. Launch the application.
2. Select a date on the calendar.
3. Enter your daily profit or loss.
   - Enter a positive number for a profit.
   - Enter a negative number for a loss.
   - Enter zero for a break-even day.
4. Optionally add a ticker symbol, tags, and notes.
5. Click Save to record your trading information.
6. Review your weekly totals, trading statistics, and performance graphs.
7. Navigate between months to review previous trading activity.

## How It Was Made

The application was developed entirely in Python using a combination of built-in modules and external libraries.

| Technology | Purpose |
| --- | --- |
| Python | Main programming language and application logic |
| Tkinter | Graphical user interface |
| calendar | Dynamic calendar layouts |
| datetime | Date management and navigation |
| Matplotlib | Equity curves and daily P&L graphs |
| darkdetect | Automatic light and dark mode detection |
| JSON | Local data storage |
| CSV | Data import and export |
| webbrowser | Robinhood and TradingView links |
| shutil | Data backups |
| copy | Undo functionality |

The main application is contained in `pnnl.py`, with the `PnLCalendar` class managing the graphical interface, user interactions, and application functionality.

A dedicated function called `compute_stats()` processes trading data and calculates performance statistics separately from the user interface.


## Project Contributors

- CJ
- Christopher
- Marcus
