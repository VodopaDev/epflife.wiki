###  How to tell the main activity to perform something ?
You should use the `OnFragmentInteractionListener<T> mListener` that all fragments extending `SuperFragment` should have.  
Simply call `mListener.onFragmentInteraction(CommunicationTag tag, T data)`.

### What are the possibilities ?
There is no limit. If you need a new interaction that doesn't already exist, add a message in `CommunicationTag` enumeration and its behaviour in `MainActivity`'s `onFragmentInteraction(tag, data)`.

### Already implemented messages  
**These messages allow diverse uses in the MainActivity**  
`SET_TITLE`: change the header title, `data` must contain a `String`  
`SET_USER`: change the current user and update the drawer accordingly, no `data` needed  
`INCREMENT_IDLING_RESOURCE`: (for testing)  
`DECREMENT_IDLING_RESOURCE`: (for testing) 
   
**These messages allow to open a specific fragment**  
_data is not needed unless specified_  
`OPEN_MAIN_FRAGMENT`  
`OPEN_SETTINGS_FRAGMENT`  
`OPEN_ABOUT_US_FRAGMENT`  
`OPEN_PROFILE_FRAGMENT`  
`OPEN_LOGIN_FRAGMENT`  
`OPEN_CHAT_FRAGMENT`  
`OPEN_CHANNEL_FRAGMENT`  
`OPEN_EVENT_FRAGMENT`  
`OPEN_EVENT_DETAIL_FRAGMENT` where `data` must contain an `Event`  
`OPEN_ASSOCIATION_FRAGMENT`  
`OPEN_ASSOCIATION_DETAIL_FRAGMENT` where `data` must contain an `Association`  
