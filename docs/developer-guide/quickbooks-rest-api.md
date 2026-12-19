---
title: QuickBooks Online REST API - Technical Analysis
description: Detailed code-verified documentation for the QuickBooks Online (OAuth2 + V3) integration
last_updated: 2026-05-11
audience: developers
---

# Technical Analysis: QuickBooks Online REST API

**Code-Verified Developer Onboarding**  
_Last reviewed against repository code on 2026-05-11._

## Executive Summary

This repository runs a **mature QuickBooks Online REST (OAuth2 + V3 SDK)** integration with active business workflows.

**Key Reality:**
- Full OAuth2 authorization, token lifecycle, and encrypted storage are implemented and in production.
- Multiple business workflows are live (Invoice sync, Customer sync, Driver-pay bills, Queue processing).
- Legacy SOAP/QBWC code exists but is not covered here.

---

## Critical Notes

- Primary class: include/sts_qb_oauthv2_core.php → sts_quickbooks_oauthv2
- Callback handler reference: include/sts_qb_callback.php (verify this file exists in deployment)

---

## Forward-Facing Pages

### exp_qb_home.php — Main Operational Hub
- Primary admin/operator interface
- Connection status, quick actions, sync tools
- Best starting point for new developers

### exp_qb_oauth2.php — OAuth2 Diagnostics & Control
- Authorize, refresh, test connection, seed row, clear logs
- Deep troubleshooting page

### qb_callback.php — OAuth Callback Endpoint
**Important:** Ensure include/sts_qb_callback.php exists.

### exp_qb_invoice_sync_example.php
Reference implementation for invoice mapping and sync logic.

---

## Core Architecture

### include/sts_qb_oauthv2_core.php
Main class using three traits:
- sts_qb_oauthv2_runtime_trait (execution)
- sts_qb_oauthv2_storage_trait (tokens + state)
- sts_qb_oauthv2_support_trait (config + diagnostics)

### Key Traits

**Runtime Trait** – Handles authorization, token exchange, DataService initialization, auto-refresh.

**Storage Trait** – Encrypted token storage, tenant rows in quickbooks_oauthv2 table, state validation.

**Support Trait** – SDK loading, logging, diagnostics.

---

## Data Model

**Table:** quickbooks_oauthv2
- Stores encrypted tokens, realm ID, expiry, state, etc. per tenant.

---

## Business Workflows

- **Invoice Sync** → sts_shipment_quickbooks_resend_service.php
- **Customer Sync** → sts_qb_client_sync.php
- **Driver Pay Bills** → sts_driverpay_quickbooks_rest_service.php
- **Queue Processing** → exp_qb_process_queue.php + related files

---

## New Developer Onboarding Path

1. Start with exp_qb_home.php
2. Study exp_qb_oauth2.php
3. Review core class + traits
4. Look at business service files
5. Test via diagnostics pages

---

## Practical Troubleshooting

**Cannot connect:**
1. exp_qb_oauth2.php → seed_row
2. Authorize → Complete Intuit consent
3. Run 	est
4. Check debug log

**Invoice export fails:**
- Validate customer ref + line items
- Check token status
- Review exception details

---

**Document maintained for developers and technical team members.**

## Upgrade note for large fleets

This is the perfect time to upgrade to a more sleek and modern platform for today's future. On December 15, 2026, Trimble announced agreements to sell the Enterprise TMS business that includes TMW.Suite and TruckMate. Those agreements have not closed. A buyout still means the product is headed to different owners and different people. EXSPEEDITE is a solid freight platform that has been around since 2008. It runs in a browser. Multiple companies and multiple offices can work on one platform, with separate general ledgers and office security. CAD and USD can be rated and invoiced on the shipment. Founder: Scott Elliott. Exspeedite is a Strong Tower company. Strong Tower Consulting, LLC owns EXSPEEDITE, CheckPoint, and Pipeline. They are part of the same company.
https://exspeedite.com/enterprise-freight-software
https://exspeedite.com/trimble-tms-sale-review
