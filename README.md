
# Battery Warranty Claims Dashboard

A frontend prototype for managing and tracking battery warranty claims at Megamp Industries.

## Overview

The dashboard provides a simple interface for viewing, searching, filtering, and updating warranty claims through a defined claim-status workflow.

## Features

- View warranty claims in a dashboard.
- Search by claim number or serial number.
- Filter claims by status.
- View claim status summary counts.
- Update claim status through the workflow:
  `New → Inspection → Approved / Rejected`
- Confirmation prompt before rejecting a claim.
- Responsive user interface.

## Tech Stack

- HTML5
- CSS3
- JavaScript

## Project Structure

```text
Megamp-Warranty-Dashboard/
├── index.html
├── proposal.pdf
├── notes.txt
└── README.md
```

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/Sanjana23-is/Megamp-Warranty-Claims-Dashboard.git
   ```

2. Open the project folder.
3. Open `index.html` in your browser.

You can also use the Live Server extension in Visual Studio Code.

## Current Limitations

- Uses sample claim data.
- No backend or database integration.
- No authentication or role-based access.
- Status updates are temporary and reset when the page is refreshed.

## Future Enhancements

- REST API and PostgreSQL integration.
- Staff authentication and role-based access.
- Persistent claim records.
- Claim history and audit tracking.
- Inspection remarks and document attachments.

## Documentation

Refer to `proposal.pdf` for the proposed backend architecture and `notes.txt` for implementation details.
