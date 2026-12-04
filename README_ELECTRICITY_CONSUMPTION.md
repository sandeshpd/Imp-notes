# SHPL Factory Energy and Resource Monitoring System

A Django-based monitoring application that automates the collection, analysis, and reporting of factory energy and utility data. It synchronizes operational data from Google Sheets, checks readings against defined thresholds, records anomalies, and emails alerts to responsible departments and management.

## Project purpose

The system replaces repeated manual review of factory consumption sheets with an automated monitoring workflow. It helps teams identify unusual consumption, production shortfalls, and low diesel stock in time to investigate and respond.

## Key capabilities

- **Automated data synchronization:** Imports electricity, water, ETP, RO, MEE, evaporation, steam, briquette, batch, diesel, solar generation, and sludge data from Google Sheets into the application database.
- **Factory dashboards:** Provides date-filtered views and summaries for factory-wide consumption and individual utility areas, including electricity, water, diesel, solar, steam and briquette, ETP, RO, MEE, evaporation, and sludge.
- **Threshold-based anomaly detection:** Compares readings against defined limits, including high-consumption checks, batch production minimums, low diesel stock, and monthly solar generation minimums. Section alert checks can be disabled for maintenance through Django Admin.
- **Automated email notifications:** Sends daily threshold summaries to management and relevant department contacts, with a separate urgent email for diesel stock below its minimum.
- **Violation tracking:** Stores detected violations in the database and synchronizes violation details to a Google Sheets tracking sheet. The alerts view supports date and department-category filtering and displays remarks from the tracking sheet.
- **Scheduled processing:** Uses Django-Q2 tasks to synchronize data, check thresholds, and send reports. The standard daily job chains data synchronization before processing; batch and solar checks run as separate scheduled jobs.

## Automated workflow

1. Scheduled tasks retrieve operational data from configured Google Sheets.
2. The application updates its database records and evaluates the applicable daily or monthly thresholds.
3. Detected anomalies are saved as violations and written to the tracking sheet.
4. Email reports are sent to the configured management and department recipients.
5. Users review consumption dashboards and violation history in the web application.

## Technology

- Python and Django
- PostgreSQL
- Django-Q2 for scheduled and asynchronous task processing
- Google Sheets API for data synchronization and violation tracking
- Pandas for reporting and statistical calculations
- Chart.js for dashboard visualizations

## Resume-ready project highlights

- Built a Django-based factory energy and resource monitoring system that automates Google Sheets ingestion, database synchronization, threshold evaluation, and anomaly reporting.
- Developed dashboards and date-filtered analytics for electricity, water, diesel, solar generation, steam and briquette, ETP, RO, MEE, evaporation, and sludge operations.
- Implemented threshold-based anomaly detection for excessive consumption, production minimums, monthly solar generation, and low diesel inventory, with alerts routed to responsible stakeholders.
- Automated scheduled data processing and email notifications with Django-Q2, including chained synchronization and processing tasks, violation persistence, and Google Sheets audit reporting.

## Operational requirements

The application requires a configured PostgreSQL database, Google Sheets API credentials and sheet access, and an email service. Scheduled automation also requires the Django-Q2 worker and scheduler to be running, with the project schedules registered using the `setup_sync` management command. Keep credentials and production configuration outside version control.
