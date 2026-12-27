## v1.2.23 - 2026-12-25

### Features
* Add the option to print invoices when adding a payment on the Invoices page.
* Add the ability to print orders from the Assessment page.
* Add the ability to upload a welcome page image, configurable alongside the login logo in settings.
* Add Assessment Tabs management.
* Add a filter option to Health Information to display either Filled or All fields.

### Fixes
* Remove General Discount and General Extra Charge.
* Fix an issue where the customized login logo was being replaced on mobile devices.

## v1.2.22 - 2026-12-12

### Fixes
* Fix an issue with treatment plans when applying a template on the Assessment page.
* Fix an issue with health information.
### Features
* Automatically populate default health information from previous visitations or appointments on the Appointments and Visitations pages.
* Set default treatment plan session number and session interval based on each clinic's settings.
* Added support for health information templates.
* View Clinic visitation count to This clinic.
* view the patient's address on the assessment page.
* Added a visitation status filter on the appointment pages to filter by completed visitation orders.
* Display the remaining sessions and planned visitations in the treatment plan.

## v1.2.21 - 2026-11-9

### Fixes
* Added a debounce delay to visitation and appointment searches to avoid sending a request on every keystroke.
* Fixed the assessment save behavior to update only the current visitation without refreshing the entire page.
* Fixed validation errors related to `visitation_id`, `appointment_id`, and `order_id`.
* Added a loading indicator when completing a visitation.
* Fixed the default register assignment for users when processing payments.
* Fixed an issue where saving an appointment without creating an invoice failed when the same appointment was opened in multiple tabs.
* Fixed the medical history notes field by increasing the maximum allowed length from 255 characters.

## v1.2.20 - 2026-10-27

### Fixes
* Fix search issues on the appointments page.
* Fix search issues on the assessment page.
* Fix printing delays.

## v1.2.19 - 2026-10-23

### Fixes
* Store activity logs when receiving results from the lab.
* Fix delays on the appointments page.
* Fix delays on the assessments page.
* Fix duplicate requests on the assessment page.
* Display medical history in the assessment page information section after saving the medical history.

### Features
* Add the patient portal.
* Add the ability to update extra charges on the invoice page.
 

## v1.2.18 - 2026-09-25
### Fixes
* Apply the filter on the Registers page  after closing the dialog.
* Translate the Amount to arabic.
* Prepare the configuration when setting up the new system.
* Delete the vital signs files.
* Fix the assessment page in vertical view so the recording button is displayed.
* Show the activity log on the Appointment page when the status is Completed.
* Fix the Clinic Resource issue related to WhatsApp Settings.
 

### Features
* Add an Address option to the menu for editing the address.
* Show a red hint, "Appointment has an old date", when the appointment date is in the past.
* Make the Patient Information section on the Assessment page responsive on mobile.
* Add the option to copy diagnosis templates on the Tools page.
 


## v1.2.17 - 2026-09-13
### Fixes
* Update the Rates page ordering to follow clinics.order. Clinics with no rates should be hidden. Clinics with a remaining balance of zero should also be hidden by default, with a filter option to show them when needed.
* Send the Order note to the SLab with the Order information.
* Hide inactive Registers from the Registers page and add a filter for Active, Inactive, and All Registers.
* Display rescheduled appointment times using the 24-hour format instead of AM/PM.
* Solve the issue of creating multiple prescriptions for the same visit.

### Features
* Show the most-used procedures in the Orders page based on clickCount.
* Add Arabic transcription to Procedures so users can search for procedures without switching the keyboard language.
* Set the refund amount by default to the negative balance amount when creating a refund, simplifying the refund process.
* Add a Creator filter to the Register Transactions page.


## v1.2.16 - 2026-09-01

### Fixes

* Fixed an issue on the **Orders** page when the user is linked to a provider.
* Fixed an issue where the **default register** was not displayed when attending an order.

### Features

* Added the ability to **record audio notes in the Assessment**.
* Changed the **Clinic** filter on the **Orders** page to a searchable multi-select with persistent selection.
* Added a **direct link to add procedures** from the **Assessment** page.
* Added a dedicated card on the **Assessment** page to display the patient's **basic information and allergies** above the visits.
* Updated the clinic selection UI  in appointment page.

## v1.2.15 - 2026-08-23

### Fixes

* Automatically assign the **Master** permission when creating a new report.
* Prevent adding a payment from an appointment when the user does not have Invoice Payment permission during the conversion to In Progress.
* Preserve the created_id in Invoice and Transaction records during updates.
* Fixed duplicate order creation when an error occurs while communicating with S-Lab.
* Added validation to prevent duplicate items from being added to the same order.
* Display validation and error messages returned by S-Lab.
* Improved handling of connection and timeout errors when communicating with S-Lab.
* Automatically grant the Master role access to newly created reports.
* Correctly display the patient's age in months when the patient is less than one year old in the Assessment.
* Fixed Rate calculation when an order is canceled without a refund.
* Display the patient's Diagnosis in the Case Sheet.
* Display the patient's Health Information in the Case Sheet.
* Added permissions for the Patient Sheet.
* Applied filters after closing the Health Information Dynamic Fields edit dialog.
* Applied filters after closing the Dynamic Fields edit dialog.
* Automatically assign the Master permission when creating a new report.
* Fix case-insensitive login to allow usernames regardless of capitalization.
* Fix the issue with browser back navigation and restoring previous filters.
* Fix the invoice date and time not being displayed correctly on mobile devices.
* Fix missing activity logs in the mobile invoice view.
* Fix the relationship between Appointment procedures and Assessment procedures.
* Fix the issue where uploading a result file from the Order page in the Assessment section was unavailable.
* Fix the Register icon layout and styling issue.
* Fix inconsistencies between the portrait and landscape Assessment views.
* Remove vital signs from all relevant sections of the system.

### Features

* Add a Payment Method filter to the Register Transactions and Transactions pages.
* Add a dedicated permission for creating invoices from the Invoices page.
* Display all users on the Send Messages page.
* Allow creating transactions without assigning them to a register.
* Add the ability to close registers.
* Set the user's assigned register as the default register.
* Add nullable `creator_id` to the `orders` table to track the order creator.

## v1.2.14 - 2026-07-29

### Fixes
* Fixed invoice and barcode printing on the Order page.
* Fixed duplicate invoice items when adding an order.

### Features
* Added the ability to create rates from the Rates page.

## v1.2.13 - 2026-07-21
### Fixes
* Fixed the Activity Log for appointments.
* Improved the mobile responsiveness of the Assessment page UI.
* Improved the Login page UI for mobile devices.
* Prevented invoice updates when no procedures are added on the Assessment page.
* Added `appName` and `loginImagePath` configuration options for the Login page.

## v1.2.12 - 2026-07-17
### Fixes
* Fixed QR code printing for orders sent to the LIS.
* Fixed an attachment loop that caused every order to send duplicate requests.
* Reduced unnecessary requests by canceling redundant requests.

### Features

* Added activity log management.

## v1.2.11 - 2026-6-29
### Fixes:
* Hide the error alert when a 502 error is returned.
* Fixed the issue with sending messages to the inbox.

### Features
* Added responsive mobile support for the Appointment and Invoice pages.
* Added "Cancel Pending" for order items.

## v1.2.10 - 2026-6-16
### Fixes:
* Fixed Arabic text search in patient names.
 

## v1.2.9 - 2026-6-13
### Fixes:
* Fixed print issue in invoice.
* Fixed phone number validation (must start with 078, 077, 075, or 079).
* Fixed WhatsApp confirmation messages not being sent from the appointment page.
 
### Features
* Added ability to clone existing roles.

## v1.2.8 - 2026-6-5
### Fixes:
* Reset selected procedures when changing provider in the order assessment page.
* Fix clinic creation and editing where the active toggle was always set to true by default.
* Hide barcode print button when LIS is not active.
* Fix phone number validation.
* Hide inactive suggestions in the assessment page.
* Replace delete order with cancel order functionality.
* Prevent changing appointment status to "In Progress" if the appointment date is in the future (must be today or earlier)

### Features
* Add ability to copy prescription templates.
* Add ability to create orders from the orders page and ability to add payments to orders and ability to send orders to LIS and ability to upload order results.
* Remove Arabic diacritics and normalize letters (e.g., "أ" → "ا").
* Use autocomplete for clinic selection in the create invoice page instead of a simple select dropdown.
* Automatically print invoice when auto-print option is enabled.
* Auto-fill payment amount based on the invoice remaining balance.
* Display patient name in transactions and rates pages.
* Add diagnoses in the suggestion page.

## v1.2.7 - 2026-4-11
### Fixes:
* Improved search to apply a `WHERE LIKE` filter on names across all items
* Fixed Health Information dynamic field type "textarea"
* Limited the number of items in the Patient List autocomplete
* Fixed handling of active and inactive states in Health Information fields
* Fixed cancel permission check on Register show
* Fixed report date range handling
* Fixed error when editing Health Information for old appointments
* Fixed error in assessment diagnoses
* Fixed issue where canceled appointments for the same patient on the same day did not show an alert
* Reloaded visitations on the Assessment page when clicking "Completed"
* Fixed issue where editing and saving Health Information fields on page 2 or later would return to the first page instead of the same page
* Fixed display of report `display_name` in the side menu
* Fixed bug where deleting a procedure from an assessment did not update the patient’s visitation card
* In the Assessment page, when a procedure is deleted, the visitations list is automatically reloaded.
* Prevented duplicate patient names when editing an appointment; the name must be unique.
* Edit Appointments Queue ui.
* Fix saving the report when using "Save as Template" in the General Assessment.
* Fix issue where page content does not reload when switching between reports.
* Fix delete report permission.
* Fix error when adding a patient with only month and day in the birth date.

### Features
* Health Information title display  the label 
* Added ability to copy Health Information fields to a new clinic
* Display clinic name and procedure name in the report filter
* Display the due balance in the visitation list if the patient’s due balance is greater than 0
* Show `attendanceOrder` in appointment pages.
* Merge patient information when duplicate records exist.
* messages & inbox: Add messages and add a message directly from the Inbox.
* Prescription Items: Mark as dispensed in Pharmacy and display this information on the Assessment page for the doctor.
* Add search for appointments by patient phone number.
* Add health information field filter: show all or show filled only.

* In the Assessment page, if a search term is not found in the local data, a **"Search Everywhere"** button will appear to allow searching across all records.
* Improved auto-close functionality: when an invoice is opened, any previously open invoice will remain open, and new procedures will be added to it instead of creating a new invoice.
* Removed validation on `dueBalance` to allow negative values.
* Display `dueBalance` in the dialog for appointments that are **Attended** or **In Progress** in payment.
* Added a filter on the Appointment pages to select by status: **Scheduled**, **Attended**, **In Progress**, **Completed**, **Canceled**.
* In the Queue-Visitations view, the visitations are displayed in the order they are attended.
* Add permission for `invoice.generalDiscountInExtraCharges`
* Show summary in rates.
* Add filters to rates.

## v1.2.6 - 2026-1-22
### Fixes:
* Fixed an issue with listing visitations on the assessment page caused by incorrect  query parameters.
* Fixed an issue in reports when sending filter parameters.
* Reordered the search input for improved layout and usability in appointment page.
* Fixed PrimeVue deprecation warning by replacing OverlayPanel with Popover in notifications.


### Features
*  Added `user Collection`   for report usage to standardize authenticated user handling.
 



## v1.2.5 - 2026-1-17
### Features
* Add notification system
* Add health information with dynamic fields

## v1.2.4 - 2025-12-20
### Fixes:
* Fixed an issue with adding payments in the assessment page Procedure tab.
* Corrected is Linked To User so it properly returns false when the user has no access this register.
* Corrected appointment-request query to return only appointments linked to the user's clinic.
* Closed the dialog after creating appointments when 'Send Confirmation to WhatsApp' is selected.
* Closed the appointment-request dialog after creating.
* Delete order together with its items in Assessments → Orders tab.
* Correct treatment plan design in case-sheet.

### Features
* Support for dynamically listing both local and remote APIs in reports.
* Set default template in diagnostics.
* Allow users to create follow-ups manually instead of being generated automatically by the system
* Add “Follow-up Start After” setting to clinic settings
* Add follow-up type, called by, and created by fields to Followups
* Add Followups and Appointments to case-sheet
 
## v1.2.3 - 2025-11-10
### Fixes:
* Show "Add Payment" button in the Procedures tab on the Assessment page when there is a due balance.

### Features:
* Dynamic report management: add filters and join with reports.
* Edit patient information in medical history.

## v1.2.2 - 2025-10-19
### Fixes:
* Fixed the search issue for products on the Add Procedure page.
* Made the product search on the page case-insensitive (works with both uppercase and lowercase characters).
* In the Assessment page, under the Procedure tab, display Total Payments and Due Balance correctly — if there are multiple open invoices, show the total Due Balance of all; if there is only one open invoice, show its Due Balance.

### Features:
* Added Diagnosis to General Assessment.
* Upload Attachment from Appointment.
* View all attachments in the assessment page under the Attachments tab, depending on the "Show All Attachments" toggle.
* View appointment notes in the assessment page.

## v1.2.1 - 2025-10-11
### Fixes:
* Menu item is now shown if it has at least one child with permission.
* Fixed an issue where adding a procedure in the dental assessment would set the **order_id** to null when adding a new procedure from the Dental Chart.
* Fixed **Last Appointment Date** to be determined based on the appointment **date** instead of **created_at**.

### Features:
* Followup management.
* Case sheet management.
* Added **Discount** and **Extra Charge** options to the procedure when creating or updating an appointment.
* Displayed **Due Balance** in the procedure assessment of previous visitations.

## v1.2.0 - 2025-09-26
### Fixes:
* Registers transaction transfer correctly and closes the transfer dialog when the transfer is completed.
* View the selected old visitation correctly when a previous date is chosen.
* Fixed issue in invoice when adding procedures from Assessment:
    - Adding a procedure from an Appointment, then navigating to Assessment and adding a new procedure, no longer duplicates old and new procedures in the invoice.
* Fixed auto-close invoice behavior from any page: procedures are now added to the correct (last) invoice before closing, instead of the first invoice.
* Fixed Create New Procedure quantity: now allows decimal values (e.g., 0.3, 0.4, 0.8) instead of requiring a minimum of 1.
* Fixed Procedure field `item.price` on Assessment page: it is now disabled after saving.
* Editing the patient name in Appointment or Invoice now updates the existing patient instead of creating a new one.
* Ratio field in Add Clinic now accepts `0` as a valid value.
* Appointment list now displays all records without pagination.
* Set default configuration values for database, database password, and project name.
* Prescription items on Assessment page now correctly merge the old array with the new one.

### Features:
* Orders management from Assessment page and Orders page.
* Ability to create a Visitation or Create Appointment linked to an order.
* View orders in Provider-Assessment.
* Add results directly in Provider-Assessment.
* Added Follow-up Management module

## v1.1.3 - 2025-09-03
### Fixes:
* Fixed sending confirmation message to WhatsApp using token in **Appointment** and **Appointment Requests** pages.
* Fixed AutoComplete procedure selection in **Appointment** and **Invoice** pages.
* Fixed AutoComplete product selection in **Stock** pages.
* Fixed patient permission visibility issue in **Assessment** page.
*  Add transaction to `RunUpdateDB` command to ensure all old database updates are executed atomically.
   - All SQL scripts and updates now run inside a `DB::transaction()`.
   - Prevents partial updates if any step fails.

## v1.1.2 - 2025-09-01
### Fixes:
* change quantity in Stock from integer to float
* remove max file size limit for attachments
* set date from date filter when adding walk-in patient
* set date from date filter when adding walk-in patient
* when searching by **Name**, the **Clinic** filter is now automatically cleared.
* Updated permissions on the **Assessment** page.
* Clear button behavior corrected on **Arabic pages**.
  **DatePicker** in filters: pressing **Enter** now triggers filtering.
* Resolved issue with **VisitationStatus filter** on the **Visitation Report** page.
* Permission check in **Assessment** page, under the **External Services** tab, for the **external-service-requests edit** link.
* Added filter to procedure select in appointment form.
* Added filter to product select in Stock form.

### Features:
* Auto-send confirmation and auto-print invoice after appointment is processed
* Add comments to treatment plan
* Add comments to treatment plan
* View last appointment in treatment plan
* Added **Procedure Income Report** to track total income and quantities grouped by procedure.
* Tools: Added feature to copy procedures with their products from `clinicSource` to `clinicDestination`.
* Added Departments in procedure.

## v1.1.1 - 2025-08-24
### Fixes:
* Appointment request status issue
* Several design issues
* Bug fixes

## v1.1.0 - 2025-08-20
### Fixes:
* External service expense issue fixed
* Fixed register total calculation after transaction cancellation
* Fixed appointment status update after cancellation
* Invoice items delete issue now replaced by cancel
* Dental chart readonly fix
* Suggestion fields issue fixes
* Open the invoice after deleting an invoice item, even if the invoice is closed.

### Features:
* New whatsApp integration service
* Online booking service
* Visitation report
* New birthday filter in patients page
