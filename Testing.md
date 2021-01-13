# testing

Time to start end-to-end testing our stack! Jesse is working on front-end testing setup, so we can run tests of each part of our stack from electron

### relay/memes/tribes

- we need 3 nodes setup for testing
  - need a way to clear them out automatically after the tests are done. Maybe a "cleanup" route that is only exposed if a certain env var is set for the container?
- using these 3 nodes we can do full interactive tests like:
  - #1 creates a tribe
  - #2 joins the tribe
  - #3 joins the tribe and uploads an image
  - #2 should see the image!
  - #1 can delete the tribe
- also we can test backward compatibility of relay containers as we update them

Running these automated tests each time we update relay will be essential for stability as we start to get more users. 
  

