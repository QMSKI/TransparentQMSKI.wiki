 ** PAGE UNDER CONSTRUCTION **

- [What is Zenodo?](#what_is_Zenodo)  
- [How does Zenodo look like?](#how_does_zenodo_look_like)   
- [Sign up to Zenodo](#sign_up) 
- [Upload data to Zenodo](#upload_data)
- [DOI and citations](#data_citation)  
- [Edit metadata, new data version, and view/download statistics](#edit_stats)

<a name="what_is_Zenodo"></a>
## What is Zenodo? 
[Zenodo](https://zenodo.org) is an open-access data repository developed under the European OpenAIRE program and maintained by CERN in Geneva, Switzerland. Researchers can deposit data, software, reports, presentation, and other outputs of their work [[1](#ref_wiki)].   

Pros of Zenodo:  
- It is free  
- It allows you to upload 50GB of data, but you can request for more  
- It provides DOIs (Digital Object Identifiers), which make your data citable and persistently available
- It allows creating communities

Cons of Zenodo:
- To add

<a name="how_does_zenodo_look_like"></a>
## How does Zenodo look like?  
The Zenodo home page is composed of three parts:  
- Top bar (red): It contains:
  - A search button to search for data in the repository  
  - Upload: To upload your data   
  - Communities: To look for communities and their data  
  - Log in and Sing up buttons  
- Recent uploads panel (purple):  It contains a list (like a blog) of the latest data uploaded. See below how data  
- Info panels (blue):

[[https://github.com/QMSKI/TransparentQMSKI/blob/master/figures/zenodo_home.png]]


For each data entry, there are specified:   
  - Date, kind of data (e.g. Dataset, software, presentation), and openness of the data  
  - Title of the data 
  - Authors  
  - Last upload date and number of upload versions  
  - View (button on the right)

<a name="sign_up"></a> 
## Sign up to Zenodo (only the first time) 
- Go to [zenodo.org](https://zenodo.org) and click `Sign up` (top-right)   
- Sign up using GitHub, ORCID, or your email address  
  - If you have GitHub account, we recommend you sing up with that. It will be easy when you need to upload your software to Zenodo to get your DOI

<a name="upload_data"></a> 
## Upload data to Zenodo  
- Click `Upload` (middle of top bar)  
- Click `New Upload` (top-left)   
- You get a page like this:  
[[https://github.com/QMSKI/TransparentQMSKI/blob/master/figures/zenodo_upload.png]]
- Upload your data (blu square in figure above):  
  - Drag and drop files or upload file with the `Choose files` button  
  - Click `Start Upload`  
  - Once the upload of all your data is completed, you can publish them by clicking `Publish`. Note that publishing the data is an irreversible step: You cannot un-publish your data. Data get a digital object identifier (DOI) once they get published, and thus become permanent. You can create various versions of your dataset (see below)  
- Fill out the metadata information (purple square):  
  - *Communities*: Type `QMKSI`. Zenodo will send a request to us and we will accept your data as part of our community data. This means that your data will be searchable when typing `QMKSI` in the Zenodo repository  
  - *Upload type*: Choose your data type  
  - *Basic information*: These fields are required and self-explanatory. Note that you can reserve a DOI before publishing your data, and use it while preparing your manuscript (for example)  
  - *License*: 
    - Access right: Specify who has access to your data:  
      - Open access: anybody can access your data  
      - Embargoed access: your data will become open access after a date you specify  
      - Restricted access: your data are visible only under your conditions  
      - Closed access: your data are visible only to you  
    License: See [here](https://github.com/QMSKI/TransparentQMSKI/wiki/How-to:-Choose-a-License) how to choose a license
  - Fill out the remaining recommended and optional fields - they are self-explanatory 
  
**Notes**:  
- You can save several time by clicking `Save` at the top or bottom of the page  
- Once you click `Publish` you cannot change the published data. However you can still change the metadata  

<a name="data_citation"></a> 
## DOI and citation
In the bottom of the left banner, you can see how to cite your data:  
<img src="https://github.com/QMSKI/TransparentQMSKI/blob/master/figures/zenodo_citations.png" alt="zenodo_citations" width="350"/>   
 
- By clicking on the DOI badge (purple rectangle), you can get code in HTML, md, rst, etc. code to insert your badge in your website, etc  
- You get the DOI of the current version of your data, or of the whole dataset (red square)  
- You get the how to cite your data both in natural text and downloadable as .bib and other formats (blue square)  

<a name="edit_stats"></a>
## Edit metadata, new data version, and view/download statistics

In the top of the left banner, you can:   
<img src="https://github.com/QMSKI/TransparentQMSKI/blob/master/figures/zenodo_edit_stats.png" alt="zenodo_edit_stats" width="350"/>  

- Edit your metadata (red square): Click `Edit` and change your metadata where needed. `Save` before closing  
- Create a new version of your data (red square): Click `New version` and upload a new version of your data, follow the [upload instruction](#upload_data)  
- See you data statistics (purple square): See the number of views and downloads and more details by clicking `See more details`


### References    
[1]<a name="ref_wiki"></a> https://en.wikipedia.org/wiki/Zenodo
