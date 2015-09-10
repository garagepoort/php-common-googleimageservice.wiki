## Usage

### Include in your page

parameters: 
  imageUrlInput: The id of the input which should be filled in with the image url the moment you click an image

     @include('GIS::googleImageSearch', array('imageUrlInput' => $imageUrlInput,'contentDivId' =>   $contentDivId))