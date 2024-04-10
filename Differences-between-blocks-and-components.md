## Blocks

Content in Google Drive or SharePoint documents can be either added as default content (such as text, headings, and links) or as blocks. Blocks are implemented within the document as a table, featuring a headline cell that specifies the block's name and potentially additional cells containing further markup.

<p>
<img src="https://github.com/ifahrentholz/eds-editorial/assets/156672452/20083256-5a21-4359-956f-fa6e7f42bcad" width="500" alt="Default content and an accordion block in a Google Document"/>
</p>

Blocks have corresponding SCSS and TypeScript files, responsible for styling the block and modifying its markup if necessary. These files are stored within the "src/blocks/{blockname}" directory. The name of the block serves as both the folder name and the filename for the SCSS and TypeScript files.

<p>
<img src="https://github.com/ifahrentholz/eds-editorial/assets/156672452/b416d0dd-4a55-45c9-a56e-4c88bd69e775" width="300" alt="Directory for blocks"/>
</p>

To utilise blocks, a default function is invoked with a block parameter, containing the generated markup of the block defined within the Google Drive or SharePoint document. This markup can either be retained as is, allowing for styling and functionality enhancements, or the data can be extracted from the markup and employed to create new markup as needed.

<p>
<img src="https://github.com/ifahrentholz/eds-editorial/assets/156672452/2776d069-9867-4ba8-8903-c746274afc75" width="500" alt="Default function of a block"/>
</p>

## Components

Components are not maintained in Google Drive or SharePoint. Instead, they can either be used within a block, which acts as a container, or added programmatically during the DOM building process.
