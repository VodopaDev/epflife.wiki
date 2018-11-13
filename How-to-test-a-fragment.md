### What is the easiest way to test a fragment ❓  

Your test can extend the class `TestWithUserAndFragment<U extends User, F extends SuperFragment>`  
This superclass provide access to a `user` and a `fragment` and launch the activity with the desired fragment.  
It also initialize the use of a `CountingIdlingResource` which normally prevents the use of inefficient sleeps 👎 .  
 
You will then need to implement two methods:  
`public void initUser()` where you need to fill at the end the wanted User (ie: `user = Utility.createTestGuest();`)  
`public void initFragment()` where it is the same as setUser() but with a fragment (ie: `fragment = MainFragment.newInstance(user);`)

### Okay but I just want to use a predefined user 👤   
Then your testing class should extend one of the 3 following classes:  
`TestWithGuestAndFragment<F extends SuperFragment>`  
`TestWithAuthenticatedAndFragment<F extends SuperFragment>`  
`TestWithAdminAndFragment<F extends SuperFragment>`  
Only `initFragment()` will be needed 😎  
  
### Examples of implementation 👍 
[With an AuthenticatedUser on an AssociationDetailFragment](https://github.com/njomeau/zuluzulu/blob/master/app/src/androidTest/java/ch/epfl/sweng/zuluzulu/Fragments/AssociationDetailFragmentTest.java)  
[With an Admin on a ProfileFragment](https://github.com/njomeau/zuluzulu/blob/master/app/src/androidTest/java/ch/epfl/sweng/zuluzulu/Fragments/ProfileFragmentTest.java)

