
IDE image control, two common methods of updating images display:

1. setImageSrc(url), assign image's url path directly works in browsers; However, in the speed-up environment in our gamebox, all images are loaded locally, which leads to image's url can not be resolved correctly.
2. setImage(index), pre-set a patern for image control to select a alternative image through IDE, multiple alternative images can be set in one time. In following code writting, only indexed mode needs to be changed to update the image currently shows.