The thumbnailer settings on `directus_settings` are stored with `scope=thumbnail`.

Options:

Key | Description | Default
--- | ----------- | ---
not_found_location | This image will be used when trying to generate a thumbnail with invalid options or an error happens on the server trying to create the image) | Returns 404
dimensions | Comma separate value of dimensions in <width>x<height> format | 200x200
quality_tags | Key-Value json string of qualities tagged with a name. Ex: `{"best": 100}`. Ranging from 0 to 100. 0 = Worst quality and smaller file size to 100 best quality biggest file size. | `{"poor": 25, "good": 50, "better":  75, "best": 100}`
actions | **WIP**; List options to perform different thumbnail generation actions. | `contain` and `crop`

Generator path: `/thumbnail/<width>/<height>/<action>/<quality>/<filename>`