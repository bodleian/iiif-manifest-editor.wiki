# What is the IIIF Manifest Editor

The aim of the IIIF Manifest Editor is to reduce the guess work and pure JSON editing when creating and/or manipulating manifests. It features a simple and easy-to-use interface with forms to edit the JSON value-pairs and drag-and-drop of images/canvases to facilitate the ordering and editing of the manifest without JSON knowledge. It will let you validate and download the created/modified IIIF manifest.

# Installation
See installation instructions of the README file on Github:
https://github.com/bodleian/iiif-manifest-editor/

# Open and modify an existing IIIF manifest
The start page of the application allows you to choose between creating a new manifest from scratch or open an existing manifest. Click on the "Open Manifest" button:

![Start Page](https://cloud.githubusercontent.com/assets/725398/17222214/66f4bae2-54f7-11e6-86bd-6172a6e03e28.png)

## Open a remote manifest
Insert the URL for the remote manifest to load and click on the "Load Manifest Button":

![Open remote manifest or upload local manifest](https://cloud.githubusercontent.com/assets/725398/19858841/52b62fbc-9f83-11e6-9074-35799cb2a9f9.png)

## Upload a local manifest
Alternatively, click on the "Choose File" button in the "From Computer" form field, this will let you choose a local file from your computer. Select a IIIF manifest (JSON) file from your computer and click on the "Open Manifest" button.

## Modify an existing manifest
Once the remote or local manifest is loaded you will see the "Edit Manifest" page:

![Edit Manifest Page](https://cloud.githubusercontent.com/assets/725398/19858835/52454572-9f83-11e6-8c73-e433c5b544d4.png)

The "Edit Manifest" page contains the following main sections:
* Main viewer (top left): view, zoom and pan current canvas, navigate through sequence, toggle metadata sidebar
* Thumbnail strip (bottom left): view canvases and navigate through sequence. Drag canvases to reorder sequence
* Action buttons (top right): create new manifest, open another manifest, download and validate current manifest (save) and close current manifest
* Metadata sidebar: view and edit manifest metadata. Add, remove and edit metadata for the manifest level, the sequence level and the canvas level

The following annotated image will explain the different sections of the "Edit Manifest" page:

![Annotated "Edit Manifest" page](https://cloud.githubusercontent.com/assets/725398/17222136/1b4750f0-54f7-11e6-84ca-98397d66715c.png)

To edit Canvas metadata, click on the "Canvas" panel header in the metadata sidebar to open it:

![Canvas metadata](https://cloud.githubusercontent.com/assets/725398/17221185/01a006fa-54f3-11e6-990a-109dcba00b81.png)

## Editing Sequence and Canvases
Right-click on any canvas in the thumbnail strip. This will pop up a context menu that let's you:
* Add an empty canvas to the left of the current canvas
* Add an empty canvas to the right of the current canvas
* Duplicate the current canvas
* Delete the current canvas

![Context Menu on Canvases](https://cloud.githubusercontent.com/assets/725398/17222745/1a64b882-54fa-11e6-8052-daacc492608d.png)

# Creating a new manifest
Click on the "New" button. You will be prompted if you would like to proceed (or cancel to download your modified manifest first). After confirming, you will be presented with an empty "skeleton" manifest with 0 canvases and placeholder metadata:

![New Manifest](https://cloud.githubusercontent.com/assets/725398/17221184/019c88fe-54f3-11e6-90f3-73cf2bb31643.png)

Edit the metadata for the new manifest in the metadata sidebar by clicking on the placeholder text or adding a new metadata field. Add a new canvas by clicking on the "Add Canvas" button in the thumbnail strip. This will add an empty canvas that can then be updated with a label or image annotation in the canvas panel of the metadata sidebar:

![Adding an empty canvas](https://cloud.githubusercontent.com/assets/725398/17221180/019a0c6e-54f3-11e6-8dfd-6a3c11cee761.png)