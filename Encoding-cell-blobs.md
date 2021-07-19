# Encoding Cell Blobs

In order to insert the cell images into the database we need to encode them as a bytearray.

## Simplese encoding.

Let the bounding box of the cell (after normalizing orientation) be width height (encoded as unsigned bytes: 0-255)

Let the location of the lower left coordinates of the box in brain-stack coordinates be x,y (16bit  unsigned int)

Each pixel is encoded as 1 unsigned byte.

Overall record for a cell is 

x,y,z,blob

Where blob is a bytearray of size 2 + height x Width
which is h,w,pixels in row by row order.

## Better encoding.

prediction based encoding:

each pixel (not in first row or first column) is predicted using the average of the pixel to it's left and the pixel above it.
(take the int value).  Compute the difference from the actual pixel value (between -255 and 255)

Use Elias Encoding to encode the difference value.

