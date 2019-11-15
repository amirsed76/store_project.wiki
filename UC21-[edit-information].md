<h2>url</h2>
/my_page/edit_personal_info                           <!-- Write your url-->

<h2>inputs</h2>
<h3>methode:</h3>
GET & POST                                        <!-- write your method -->
<p>if methode = GET: show the privious valuse in the page.</p>
<p>if methode = POST: send new valuse to backend for updateing the user info. </p>

<h3>format:</h3>

<p>note : input used when methode is post and we want to send info to backend</p>

<pre><code>
{
"new_username":<username>,
"new_password":<password>,
"new_password_confirm:<password_confirm>,
"new_first_name":<first_name>,
"new_last_name":<last_name>,
"new_email":<email>,
"new_phone_number":<phone_number>,
"new_city":<city>,
}
</code></pre>


<h3>example:</h3>                         
                                             <!-- write your example of input -->
<pre><code>
{"new_username":"p.amn",
"new_password":"123456",
"new_password_confirm":"123456",
"new_first_name":"parisa",
"new_last_name":"amani",
"new_email":"p.amani@gmail.com,
"new_phone_number":"09134752687",
"new_city":"isfahan",
}
</code></pre>


<h2>outputs</h2>

if  new username already exists.
<pre><code>
{
    "username": [
        "A user with that username already exists."
    ]
}
</code></pre>

if password != password_confirm:
<pre><code>
{
    "non_field_errors": [
        "Passwords don't match"
    ]
}
</code></pre>

if email is invalid:
<pre><code>
{
    "email": [
        "Enter a valid email address."
    ]
}
</code></pre>

if len of password is less than 8:
<pre><code>
{
    "password": [
        "This password is too short. It must contain at least 8 characters."
    ]
}
</code></pre>

if all is true:
<pre><code>
{
"id": request.user.customer,
"new_username":<username>,
"new_password":<password>,
"new_password_confirm:<password_confirm>,
"first_name":<first_name>,
"last_name":<last_name>,
"email":<email>,
"phone_number":<phone_number>,
"city":<city>,

}
</code></pre>

example of output:
<pre><code>
{
"id":request.user.customer,
"new_username":"p.amn",
"new_password":"123456",
"new_password_confirm":"123456",
"new_first_name":"parisa",
"new_last_name":"amani",
"new_email":"p.amani@gmail.com,
"new_phone_number":"09134752687",
"new_city":"isfahan",

}


