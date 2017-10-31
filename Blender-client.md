Batchd comes with an addon for Blender, which allows to enqueue jobs for rendering into batchd.

The addon is very simple (for now it is mostly an example), but already useful. To install it:

    $ cp -R .../batchd/python/batchd ~/.config/blender/2.78/scripts/addons/

After that, start blender and enable the addon in addon settings (search by "batchd"). You will have to specify manager URL, user name and password there. Also it is required to specify name of job type.
It is required that this job type has one InputFile parameter named "input" and one OutputFile parameter named "output".

![Addon preferences](https://user-images.githubusercontent.com/284644/32238432-8f984566-be89-11e7-90da-e20855b30cab.png)

Go to T panel in 3D view -> Misc -> Submit to batchd. Output file path will be taken from rendering settings.

![Addon panel](https://user-images.githubusercontent.com/284644/32238332-5373ef54-be89-11e7-9302-5dc0881444ee.png)