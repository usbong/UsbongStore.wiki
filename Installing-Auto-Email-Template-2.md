# Auto-Email Template 2

The update is a major auto-email admin update.

(1) It gives the user access to a new template - **email_frame_single_template.php**.

(2) It modifies control logic to allow image uploads using auto-email admin.

(3) It modifies control logic to only show forms related to specific templates.

The steps below should first be done on a local development server.

If the admin does them successfully, the admin can then do them on live server.

# Step 1: Backup

(1) Back up files in UsbongStore/usbong_store/assets/images

    Management feature can delete image files when editing entries.

    In case something unexpected happens, be sure you have a back up.

(2) Back up database.

    Management feature can update auto-email table.

    In case something unexpected happens, be sure you have a back up.

# Step 2: Import New SQL

(1) Import sql below.

https://github.com/usbong/UsbongStore/blob/master/auto-email/usbong_store_auto_email_v07_to_v08.sql

(2) This adds `data_01_type to data_05_type` columns in `auto_email_template` table.

(3) This adds row 2 in `auto_email_template` table.

(4) After importing:

(a) check that auto_email_template two new columns: `data_01_type` to `data_05_type`. The first template should have values set to "text" on the new columns.

(b) check that the new template, row 2 (`email_frame_single_template`) is now in `auto_email_template table`.

(5) If check items pass, proceed to next step.

# Step 3: Set Permissions for Image Folders

(1) Allow apache web user to have read and write access to new folder below:

UsbongStore/usbong_store/assets/images/auto-email/uploads

This is the command: `sudo chown username: directory`

Usually, the apache web user's username is: `www-data`

# Step 4: Update Code

(1) Use the commit below to know which files were modified:

https://github.com/usbong/UsbongStore/pull/45/files

(2) Reflect affected files in server (preferably using git, if not possible, then manually).

(3) Try to create a new email using:

https://store.usbong.ph/index.php/auto-email/create/template/1

(4) Check that you can now choose two templates.

(5) Check that you can create a new email using the new template, i.e. **email_frame_single_template**.

(6) Check that you can edit an email tied to the new template.

(7) Check that you can send out an email created using the new template.

Note that when an email is sent out, the images will NOT show on the email received when the said image is not stored in the live server. It's because gmail needs access to the image.