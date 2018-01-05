# Product Management Feature

The updates below gives admin access to three new pages:

(1) Manage Products Home Page: https://store.usbong.ph/index.php/manage

(2) Add Product Page: https://store.usbong.ph/index.php/manage/add

(3) Edit Product Page: https://store.usbong.ph/index.php/manage/edit/[product_id]

The steps below should first be done on a local development server.

If the admin does them successfully, the admin can then do them on live server.

# Step 1: Backup

(1) Back up files in UsbongStore/usbong_store/assets/images

    Management feature can delete image files when editing entries.

    In case something unexpected happens, be sure you have a back up.

(2) Back up database.

    Management feature can update product table.

    In case something unexpected happens, be sure you have a back up.

# Step 2: Import New SQL

(1) Import sql below. This adds two columns in product table: show and external_url.

[https://github.com/usbong/UsbongStore/blob/master/auto-email/product_table_add_external_url_and_show_v01.sql](https://github.com/usbong/UsbongStore/blob/master/auto-email/product_table_add_external_url_and_show_v01.sql)

(2) After importing:

    (a) check that product table has two new columns: show and external_url.

    (b) check that old items inside product table uses default entries for show (1) and external_url (NULL).

(3) If check items pass, proceed to next step.

# Step 3: Update Code

(1) Use the commit below to know which files were modified:

    https://github.com/zent-lim/UsbongStore/commit/73e54fec50348705c6bb7b6a7d44410cc7d8b268

(2) Reflect affected files in server (preferably using git, if not possible, then manually).

(3) Check that Usbong home page loads properly.

    SQL queries were updated to only retrieve products where show is 1.

(4) If check items pass, proceed to next step.

# Step 4: Set Permissions for Image Folders

(1) Identify your apache web user.

    (a) Note the write permissions for the directory below:

        UsbongStore/usbong_store/assets/images/beverages

    (b) I use the ff:

         cd /XXX/UsbongStore/usbong_store/assets/images

         ls -la beverages

    (c) I get the ff:

        drwxrwxrwx  2 zent zent  4096 Oct  5 12:39 beverages

    (b) Temporarily, set the folder below to allow anyone to write into it.

        UsbongStore/usbong_store/assets/images/beverages

    (e) I use the ff:

        cd /XXX/UsbongStore/usbong_store/assets/images/beverages

        chmod a+w .

        ls -la /XXX/UsbongStore/usbong_store/assets/images/beverages

    (f) Access add feature using url:

        https://store.usbong.ph/index.php/manage/add

    (g) Create a new item under beverages but set show to 0.

    (h) Check the owner and group of newly created image file in beverages folder:

        ls -la /XXX/UsbongStore/usbong_store/assets/images/beverages/*

(2) Revert beverages folder to original permissions.

(3) Now, that you know who the apache webuser is, update the permissions for the folders (and the files in them) below such that the apache web user has read and write access to them. Give as few write permissions to tighten security.

    (a) all

    (b) beverages

    (c) books

    (d) books-beverages

    (e) childrens

    (f) comics

    (g) food

    (h) manga

    (i) merchants

    (j) miscellaneous

    (k) promos

    (l) textbooks

    (m) toys_and_collectibles

(4) Check the ff:

    (a) Check that you can use add feature

        https://store.usbong.ph/index.php/manage/add

    (b) Check that you can use edit feature

        https://store.usbong.ph/index.php/manage/edit/[product_id]
