<h2>informatio of usecase</h2>
login in site
<h2>url</h2>
/accounts/login/                           <!-- Write your url -->

<h2>inputs</h2>
<h3>methode:</h3>
post                                         <!-- write your method -->

<h3>format: </h3>

<pre><code>
{
"login":<username>,
"password":<password>,
}
</code></pre>


<h3>example:</h3>                         
                                             <!-- write your example of input -->
<pre><code>
{
"login":"amir",
"password":"amir1442",
}
</code></pre>


<h2>outputs</h2>

if  username or password is wrong : 

<pre><code>
{
    "detail": "Login or password invalid."
}
</code></pre>

if all is True : 
<pre><code>

{
    "detail": "Login successful"
}
</code></pre>


