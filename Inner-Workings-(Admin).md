<h3>Create a Pictorial form</h3>

We have a form that does a POST request to our server. From there, the API server takes over and takes us to the next step.
<pre>    
    <form id="frmUploader"
        enctype="multipart/form-data"
        action="http://128.xxx.83.231/api/Upload"
        method="POST">
        <input type="file" name="imgUploader" id="imgUploader" multiple/>
        <input type="submit" name="submit" id="btnSubmit" value="Upload"/>
     </form>
</pre>