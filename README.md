# Blue Nova Group website

Home page

- make changes in "index.html"
- website link is https://www.blue-nova-group.com/

To add new post:

- copy <article class="post"> block in the Updates section of index.html

Homepage demo preview uses the images in 
- assets/preview
  
To update demo preview:
- pip install numpy pillow matplotlib
- Run python tools/make_preview.py path/to/bluenovasphere/data
- Commit new images to assets/preview

For scenarios:
- tools/make_preview.py
- index.html (buttons, width, height)
