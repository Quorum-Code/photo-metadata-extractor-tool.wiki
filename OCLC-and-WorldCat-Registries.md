# What is a Registry?

In the terms of the PMET program a registry is a given library's record of books. So when you search for a document or piece of media you're searching other library's databases for records.

## Why you might want to add more registries to your query

* Increases the chance of returning a document

* Certain registries may specialize in the kind of document or media you are searching for

# Adding a new Registry to your Query

## Finding the Registry/Institution ID

1. OCLC has two sites which you can search for registries. [WorldCat Reigstry](https://registry.worldcat.org/webservices/registry/Institutions) or [OCLC Libraries](https://www.oclc.org/en/contacts/libraries.html).

*In this documentation we'll be using the first link above to search for an institution. Both pages can lead to the same results but have different methods of searching for an institution.*

2. On the [WorldCat Reigstry](https://registry.worldcat.org/webservices/registry/Institutions), enter the common name of the institution you'd like to find and click search.

![init-search](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/b18eca32-49b0-4541-8d4f-0713afa51a34)

3. Find and select the institution you're looking for.

![search-results](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/527f91d5-0a11-441a-9d4f-64c5d332d6e3)

4. Once you're on the institution pages, look at the URL and copy the number at the end, that's the unique institution ID. (In our example it's 285)

![inst-url](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/3e68066b-ca6a-4fdc-80f3-12cf86997607)

## Adding the Institution ID to your PMET Configuration

1. Navigate to your `User` folder on your computer. This can be unique to each device but it should be the name of the account you are logged into on the given device.

2. Next find the `pmet` folder, as long as you've run the program once before the folder will be created in your user folder.

![user-folder](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/3a9c20d0-70ce-4da9-bd92-d2ee2c69f814)

3. Then find the `pmet-data.json` file and open it with a text editor, like Notepad.

![pmet-data](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/0adf7a49-ea2b-4944-a12c-ccf59bdc8f7c)

4. Scroll to the bottom of the file and find a property called `"heldByInstitutionID"`.

![inst-ids](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/d8b6dae3-8533-43f2-8760-79be92121a6e)

5. Add the institution ID to the list, if not properly formatted it may break parts of the program. Make sure commas are between each of the ID's and that all the entire list is surrounded by the quotation marks like below.

![inst-ids-with-new](https://github.com/Quorum-Code/photo-metadata-extractor-tool/assets/129233896/c0911b9e-67d1-4040-a91f-e6f648ee447b)


