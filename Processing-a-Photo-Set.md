# Processing a Photo Set

## Before Getting Started...

### 1. Verify Program Installed
The following instructions assume you have opened the program, if you have not, follow the instructions [here]() and return to this page once complete.

### 2. Verify Valid Photo Set
Having a well-formed photo set improves the chances of getting useful results from the processing. You can find best practices for taking and managing photos [here]().

### 3. Verify Set OCLC Credentials

***

## Processing the Photo Set

### 1. Move to the Extraction Page

Click on `Extraction` to move to the dedicated page.

![move-to-extraction-page](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/9130268a-0997-41f7-aa91-2211b19344c4)

***

### 2. Select the photo set folder

Click the `Photo Folder` button and select the photo-set folder.

![open-file-explorer](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/61682a9a-e5a2-4cdd-ad3f-f4ab468ec3b2)

![select-photo-set-folder](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/3e58f53a-0a23-4721-b5c8-ffb89b58477a)

***

### 3. Start Extraction

Click the `Process Photos` button to start the extraction, this can take a significant amount of time depending on the system and the number of photos being processed. 

*Did the program crash?* If so, you may need to install the Machine learning Models, instructions can be found [here](https://github.com/Quorum-Code/photo-metadata-extractor-tool/wiki/Installing-PMET#installing-mlm).

![start-extraction](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/606af348-1b8e-45d9-9aa6-644840c7c598)

***

### 4. Wait for the Extraction to complete

Wait for the `Text Extraction in Progress` to change to `Text Extraction Complete`. Once the extraction is complete the program will automatically select the extracted data to be queried.

![extraction-in-progress](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/2d789db1-66a0-466b-bf74-929e3cd2582f)

![extraction-complete](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/8b9f054f-2544-492f-b3e3-1ca07ec4a982)

***
### 5. Edit Extraction

Once the photo extraction has been completed, the user may edit the extracted data in the "OCR Extraction Processing" tab. Select the most recently completed extracted file, edit the needed entries and click the save button at the bottom of the page.

![ocr-extract-page](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/135068971/4df06fe9-09d2-47a6-a182-ee383bc02b53)
![ocr_ext_page_ext_sel](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/135068971/83f38d5d-91ae-4936-9e52-564f63792088)
![ocr_ext_save](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/135068971/b06b8108-5156-4a8c-846e-5be872667a9b)

Note: In order to load or save an extract the file needs to have been produced or match the columns of a sheet produced by the "Process Mode" setting found in the "Settings" tab. In other words, if you are editing a "Pair-Photo" extract the sheet will only save if the setting is in "Pair-Photo".    

***

### 6. Start Querying

Once the photo extraction has been completed, press the `Process Queries` button to start the queries.

![start-querying](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/bcac8dc8-3650-4f22-a4d3-d0de0a380ec5)

***

### 7. View the results

Once the process finishes a popup will appear, click `Yes` to open the results in the file explorer. The resulting file will be selected in the file explorer.

The default location of extraction results is in a folder within the PMET program folder called `extracted_data`.

![querying-finished](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/4a12586d-a028-4308-b280-af2429ce9e10)

![querying-result](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/c62a4ff3-a473-4390-a945-b9833d081e02)
