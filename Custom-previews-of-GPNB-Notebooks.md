Since much of the GPNB UI improvements over standard Jupyter are dynamic and/or Javascript, they do not render using the default nbviewer resulting in non-representative and ugly notebook previews.  At this time, I don't know of a way to automatically create fully realized previews of the notebooks, but as an intermediate step, we can generate web page screenshots that are complete with dynamic elements, and replace the auto-generated preview.html with a new html file that displays the screenshot.

In the current (10/24/18) implementation, the image files need to be hosted somewhere other that in Jupyter, so for the first pass we are hosting the images at datasets.genepattern.org (i.e. on S3).

## Procedure to use Screen cap for Notebook Previews

### Setup

1. Install the "Full Page Screen Capture" (by mcroles.com) Chrome extension

https://chrome.google.com/webstore/detail/full-page-screen-capture/fdpohaocaechififmbbbbbknoalclacl

2. Open its extension settings.  Right click on it in the chrome toolbar and pick "options".  Then under "Download>>PDF Size" select "full image.

This prevents it from generating page breaks but instead giving one continuously scrolling pdf.  This may not be truly necessary unless you use a pdf.  We use a PNG instead (below) as the image is handled more consistently by most browsers


### Taking a PNG to be the GPNB preview

1. Open the notebook desired

2. Run all steps desired to generate output panels and any graphics that are desired to be in the preview.

3. (Optional) click on the "+" for all GPNB UI sections to re-open the UIs above the outputs

4. Click on the "Full Page Screen Capture" on the Chrome toolbar.  Wait for the pac-man game to complete (trust me, this will make sense when you do it)

5. Save as preview.png.


### Editing the PNG

1. Open the PNG in the editor of your choice.  Remove the GPNB header and the edges of the image (where the GenePattern thumb will be visible) and resave.

2. (Optional) When saving, you may downsample to a lower resolution (eg 100dpi) to make the image smaller and thus faster to load.  You may also consider saving as JPG instead.


### Setting a full-page notebook image as the preview 

1. Upload the edited preview image to datasets.genepattern.org under     
    
    data/module_support_files/GPNB_Previews/**<NOTEBOOK_ID> ** 

where **<NOTEBOOK_ID>** is the numeric ID of the notebook.  You can find this by doing a preview of the notebook from the public notebooks tab (it will show you the old preview at this point).  e.g. https://notebook.genepattern.org/services/sharing/notebooks/136/preview/

2. Create a preview.html file using this as a template.
 
    https://datasets.genepattern.org/data/module_support_files/GPNB_Previews/preview.html
    
 Edit the src url at the very end of this file to have the path to your new preview image on datasets.genepattern.org   

2. Upload preview.html to the GPNB head node.  

First make sure you can upload to the directory
    i. SSH into the GPNB head node.
    ii. cd /home/thorin/repository/notebooks/**<OWNER GPNB ID>**/**<NOTEBOOK_ID>**
    iii. chmod a+w preview.html

Now copy up the new preview.html

    scp preview.html **<EC2 USER>**@**<GPNB_HEAD_NODE>**:/home/thorin/repository/notebooks/**<OWNER GPNB ID>**/**<NOTEBOOK_ID>**/preview.html

3. Test the new preview

 https://notebook.genepattern.org/services/sharing/notebooks/**<NOTEBOOK_ID>**/preview/
    
    
    
    

