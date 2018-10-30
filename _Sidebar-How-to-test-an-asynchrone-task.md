# How to test an asynchrone class
## What is an asynchrone class
It's all class that do a task in an asynchronous way. For instance, Firebase, Httprequest, an AsyncTask etc...

## How to test from a fragment test
@see `AssociationsGeneratorFragmentTest.java` for implementation exemple

### Step 1 : In your fragment 
#### Before your async task : 
You need to tell your tests to start waiting your task is done !
Just call the MainActivity function `incrementCountingIdlingResource()`. You can do this by sending a message to the main activity : 
        `mListener.onFragmentInteraction(CommunicationTag.INCREMENT_IDLING_RESOURCE, true);`
#### After your async task :
You need to tell your tests that the job is done !
Tell the mainactivity once it's done :
`mListener.onFragmentInteraction(CommunicationTag.DECREMENT_IDLING_RESOURCE, true);`

### Step 2 : In your tests 
Just register the ressource in your @Before function : 
        `IdlingRegistry.getInstance().register(mActivityRule.getActivity().getCountingIdlingResource());`

:information_source: You need to do a test on a OnView if you want your test to wait (if needed) !

The test will start waiting when he sees a increment. And stops waiting on decrement.
