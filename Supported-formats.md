Since WiPersona is running on the browser, format support depends purely on the browser, see https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types#common_image_file_types. Therefore, for performance reasons is recommended to use webp (most compatible format) or avif if you are running a modern web browser, those formats also supports animated sequences.

## Common image file types

The image file formats that are most commonly used on the web are listed below.

<table class="standard-table">
  <thead>
    <tr>
      <th scope="row">Abbreviation</th>
      <th scope="row">File format</th>
      <th scope="col">MIME type</th>
      <th scope="col">File extension(s)</th>
      <th scope="col">Summary</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">
        <a href="#apng_animated_portable_network_graphics">APNG</a>
      </th>
      <th scope="row">Animated Portable Network Graphics</th>
      <td><code>image/apng</code></td>
      <td><code>.apng</code>, <code>.png</code></td>
      <td>
        Good choice for lossless animation sequences (GIF is less performant).
        AVIF and WebP have better performance but less broad browser support.<br />
        <strong>Support:</strong> Chrome, Edge, Firefox, Opera, Safari.
      </td>
    </tr>
    <tr>
      <th scope="row"><a href="#avif_image">AVIF</a></th>
      <th scope="row">AV1 Image File Format</th>
      <td><code>image/avif</code></td>
      <td><code>.avif</code></td>
      <td>
        <p>
          Good choice for both images and animated images due to high performance and royalty free image format.
          It offers much better compression than PNG or JPEG with support for higher color depths, animated frames, transparency, etc.
          Note that when using AVIF, you should include fallbacks to formats with better browser support (i.e. using the <code><a href="/en-US/docs/Web/HTML/Element/picture">&#x3C;picture></a></code> element).<br />
          <strong>Support:</strong> Chrome, Edge, Firefox, Opera, Safari.
        </p>
      </td>
    </tr>
    <tr>
      <th scope="row"><a href="#gif_graphics_interchange_format">GIF</a></th>
      <th scope="row">Graphics Interchange Format</th>
      <td><code>image/gif</code></td>
      <td><code>.gif</code></td>
      <td>
        Good choice for simple images and animations.
        Prefer PNG for lossless <em>and</em> indexed still images, and consider WebP, AVIF or APNG for animation sequences.<br />
        <strong>Support:</strong> Chrome, Edge, Firefox, IE, Opera, Safari.
      </td>
    </tr>
    <tr>
      <th scope="row">
        <a href="#jpeg_joint_photographic_experts_group_image">JPEG</a>
      </th>
      <th scope="row">Joint Photographic Expert Group image</th>
      <td><code>image/jpeg</code></td>
      <td>
        <code>.jpg</code>, <code>.jpeg</code>, <code>.jfif</code>,
        <code>.pjpeg</code>, <code>.pjp</code>
      </td>
      <td>
        <p>
          Good choice for lossy compression of still images (currently the most popular).
          Prefer PNG when more precise reproduction of the image is required, or WebP/AVIF if both better reproduction and higher compression are required.<br />
          <strong>Support:</strong> Chrome, Edge, Firefox, IE, Opera, Safari.
        </p>
      </td>
    </tr>
    <tr>
      <th scope="row"><a href="#png_portable_network_graphics">PNG</a></th>
      <th scope="row">Portable Network Graphics</th>
      <td><code>image/png</code></td>
      <td><code>.png</code></td>
      <td>
        <p>
          PNG is preferred over JPEG for more precise reproduction of source images, or when transparency is needed. WebP/AVIF provide even better compression and reproduction, but browser support is more limited.<br />
          <strong>Support:</strong> Chrome, Edge, Firefox, IE, Opera, Safari.
        </p>
      </td>
    </tr>
    <tr>
      <th scope="row"><a href="#svg_scalable_vector_graphics">SVG</a></th>
      <th scope="row">Scalable Vector Graphics</th>
      <td><code>image/svg+xml</code></td>
      <td><code>.svg</code></td>
      <td>
        Vector image format; ideal for user interface elements, icons, diagrams, etc., that must be drawn accurately at different sizes.<br />
        <strong>Support:</strong> Chrome, Edge, Firefox, IE, Opera, Safari.
      </td>
    </tr>
    <tr>
      <th scope="row"><a href="#webp_image">WebP</a></th>
      <th scope="row">Web Picture format</th>
      <td><code>image/webp</code></td>
      <td><code>.webp</code></td>
      <td>
        Excellent choice for both images and animated images.
        WebP offers much better compression than PNG or JPEG with support for higher color depths, animated frames, transparency etc.
        AVIF offers slightly better compression, but is not quite as well-supported in browsers and does not support progressive rendering.<br />
        <strong>Support:</strong> Chrome, Edge, Firefox, Opera, Safari
      </td>
    </tr>
  </tbody>
</table>

> [!NOTE]
> The older formats like PNG, JPEG, GIF have poor performance compared to newer formats like WebP and AVIF, but enjoy broader "historical" browser support. The newer image formats are seeing increasing popularity as browsers without support become increasingly irrelevant (i.e. have virtually zero market share).

> _Image file type and format guide - Web media technologies | MDN. (2024, September 16). MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types#common_image_file_types_


## Videos?
WiPersona doesn't support videos due to programming logic (it uses CSS backgrounds). This approach offers benefits such as preventing stoping of animation and reducing flickering when changing avatars. Therefore, if the browser supports videos as CSS Backgrounds for some reason, it may work, but it is not recommended.