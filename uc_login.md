<h2>informatio of usecase</h2>
login in site
<h2>url</h2>
POST /rest-auth/login/                         <!-- Write your url -->

                                <!-- write your method -->

<h3>format: </h3>

<pre><code>
{

    "username": "",
    "email": "",
    "password": ""

}
</code></pre>
note : email is optional

<h2>outputs</h2>

if  username or password is wrong : 

<pre><code>
{
    "non_field_errors": [
        "Unable to log in with provided credentials."
    ]
}
</code></pre>

if all is True : 
<pre><code>

{
    "key": "f0570c28677f3683bb588adf2fff38806a47b4f3"
}
</code></pre>


