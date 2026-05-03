# MKC Developmental Commission Dashboard

Google Apps Script web application for managing employees and projects.

## Setup
1. Open Google Sheets → Extensions → Apps Script
2. Paste Code.gs content into Code.gs
3. Create Dashboard.html file and paste HTML code
4. Run setupDashboard() function
5. Deploy as web app

## Project Status Logic
| Years from Signing | Status |
|-------------------|--------|
| > 5 years | Expired |
| 4.5 - 5.5 years | Terminal Report |
| 2.0 - 2.5 years | Mid Term |
| < 5 years | On The Way |
| No signing date | Excluded |

## Sheets Structure
### Employees
S/N | ET No. | Full Name | Gender | Department | Position | Office Type | Hire Date | Duration | Phone | Email | Status

### Projects
S/N | ET No. | Project Name | Project Place | Region | Agreement Signed Date | Agreement End Date | Update Date | Agreement Signed For | Progress Years | Project Status
