### Total time spent on project: 72h
### 9.3.2017 (3h)
- Project started
- Landing page configured
- Database table for basic stock information made
### 11.5.2017 (2h)
- Travis and Heroku deploy pipe configured
### 14.5.2017 (5h)
- Alpha Vantage stock API added
- Bootstrap added
- Stock view now has 3 month movement calculated
### 15.5.2017 (4h)
- CSV import for symbols added (NASDAQ and NYSE)
### 16.5.2017 (5h)
- XETRA instrument list import added
### 17.5.2017 (6h)
- Since Google decided to not support finance API anymore I made my own scraper. Yay!   
### 18.5.2017 (7h)
- Refactored Stocks to NasdaqInstruments
- Refactored folder structure for tests
- Upgraded to Rails 5.0.3 to avoid deprecation warnings
### 19. -21.5.2017 (~20h)
- Lots of test writing and test env configuring with rspec & capybara
- Test coverage now 100%  
### --- 50h mark! (52) ---  
### 24.5.2017 (2h)
- Coveralls line coverage report added
### 25.5.2017 (8h)
- Made first Data Model with yuml.me
- Added symbol field for XetraInstrument
- Updated csv parsing for XetraInstrument. Now imports only real tradable stocks on market + symbol
- Updated tests
### 23.12.2017 (4h)
- Added Yahoo finance scraper
- Tests added
### 24.12 (4h)
- Bundle updated
- Fix and add tests and database config updated
- Map Yahoo scraper results to finance object
### 25.12 (2h)
- Some more Yahoo to object mapping and tests
- Added delayed_job gem for background jobs
- Csv read is now ran on background