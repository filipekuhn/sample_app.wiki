**3.1 Excercises**  
1. Confirm that Bitbucket renders the Markdown for the README in Listing 3.3 as HTML.  
**Answer:** 
2. By visiting the root route on the production server, verify that the deployment to Heroku succeeded.  
**Answer**:    
2017-08-29T21:54:06.393545+00:00 heroku[router]: at=info method=GET path="/favicon.ico" host=shielded-reef-33892.herokuapp.com request_id=7b2ddbba-60fa-4e02-945c-c4edb12ff357 fwd="200.134.81.117" dyno=web.1 connect=0ms service=1ms status=200 bytes=143 protocol=https   

**3.10 Exercises**   
1. Generate a controller called Foo with actions bar and baz.
**Answer:   
$ rails g controller Foo bar baz  
Running via Spring preloader in process 16622  
      create  app/controllers/foo_controller.rb   
       route  get 'foo/baz'  
       route  get 'foo/bar'  
      invoke  erb  
      create    app/views/foo  
      create    app/views/foo/bar.html.erb  
      create    app/views/foo/baz.html.erb  
      invoke  test_unit  
      create    test/controllers/foo_controller_test.rb  
      invoke  helper  
      create    app/helpers/foo_helper.rb  
      invoke    test_unit  
      invoke  assets  
      invoke    coffee  
      create      app/assets/javascripts/foo.coffee  
      invoke    scss  
      create      app/assets/stylesheets/foo.scss**     
2. By applying the techniques described in Box 3.1, destroy the Foo controller and its associated actions.  
**Answer:   
$ rails destroy controller Foo bar baz  
Running via Spring preloader in process 16798  
      remove  app/controllers/foo_controller.rb  
       route  get 'foo/baz'  
       route  get 'foo/bar'  
      invoke  erb  
      remove    app/views/foo  
      remove    app/views/foo/bar.html.erb  
      remove    app/views/foo/baz.html.erb  
      invoke  test_unit  
      remove    test/controllers/foo_controller_test.rb  
      invoke  helper  
      remove    app/helpers/foo_helper.rb  
      invoke    test_unit  
      invoke  assets  
      invoke    coffee  
      remove      app/assets/javascripts/foo.coffee  
      invoke    scss  
      remove      app/assets/stylesheets/foo.scss**  
  
 


