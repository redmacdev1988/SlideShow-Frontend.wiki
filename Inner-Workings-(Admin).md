### Create a Pictorial form

We have a form that does a POST request to our server. From there, the API server takes over and takes us to the next step:

<pre>
      <form id="frmUploader" enctype="multipart/form-data" action="http://128.xxx.83.231/api/Upload" method="POST">
        <input type="file" name="imgUploader" id="imgUploader" multiple />
        <input type="submit" name="submit" id="btnSubmit" value="Upload" />
     </form>
</pre>

`  
    <form id="frmUploader" enctype="multipart/form-data" action="http://128.xxx.83.231/api/Upload" method="POST">
        <input type="file" name="imgUploader" id="imgUploader" multiple />
        <input type="submit" name="submit" id="btnSubmit" value="Upload" />
     </form>
`


### Editing description

For editing description, we first let the user see what's currently in the database.
Hence, I first gave a div with id editingSection in order to reserve space to contain the data:

`
    <div id="editingSection">
    </div>
`

