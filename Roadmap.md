## To be done
Add ZeroMQ.  

Add Celery.  

US-10: Add separate function for editing db.  

## Done
US-9: Check statuses and update them in db.  

US-8: Added 'add_website' and 'show_websites' functions, html, css.  

US-7: Add init_db function.  

US-6: Start with database.  

US-5: Start with some html.  

US-4: Get statuses of several websites. Choose 3 websites. Create a dict where keys are urls and values are statuses. Every time user updates the root page, go through dict, get statuses of websites and update dict values with them. Return the table with urls and statuses.  

US-3: Add check to the status code. If it is ok return '<url> status: OK'. If not - '<url> status: NOT OK'.  

US-2: Create a function that sends request to some <url> and returns status code of the request. Use 'requests' module.  

US-1: Create simple 'Hello, World!' app to make friends with flask.  
