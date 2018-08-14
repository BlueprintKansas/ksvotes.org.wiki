## The ref feature

You can use the KSVotes `ref` feature to send a reference code to initiate a registration
session.

This example HTML snippet shows how you can create a form,
gather input, and then redirect to KSVotes.

```html
<html>
<body>
 <div>
  <h1>KSVotes.org test</h1>
   <form id="ksvotes" method="POST" action="https://stage.ksvotes.org/ref?ref=wiki-example">
    <div>
     <input name="name_first" value="" > First Name
    </div>
    <div>
     <input name="name_last" value="" > Last Name
    </div>
    <div>
     <input name="dob" value="" placeholder="mm/dd/yyyy"> DOB
    </div>
    <div>
     <input name="email" value="" placeholder="you@example.com" type="email"> Email
    </div>
    <div>
     <input name="phone" value="" placeholder="555-555-5555" type="tel"> Phone
    </div>

    <button id="submit">Submit</button>
 </div>

 <script src="https://code.jquery.com/jquery-3.3.1.slim.min.js"></script>
 <script>
   $('#submit').on('click', function(ev) {
     let $form = $('#ksvotes');
     let $payload = $form.serialize();
     alert("Save " + $payload + " and then redirect to ksvotes.org");
   });
 </script>
</body>
</html>
```