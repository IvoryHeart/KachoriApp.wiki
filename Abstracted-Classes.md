Open Imgur uses several different abstract classes for Activities, Fragments, Adapters, and Imgur Objects. If creating one of the following items, they should derive from their base classes. All abstracted classes that deal with activities and fragments take care of calling ```Butterknife.inject(...)``` as well as ```Butterknife.destroy(...)``` where appropriate. 

##[BaseActivity](https://github.com/Kennyc1012/OpenImgur/blob/master/src/main/java/com/kenny/openimgur/activities/BaseActivity.java)
Base Activity is used as a base for all activities. It provides several helper methods for ease of use.
```java
/**
 * Shows a Dialog Fragment
 *
 * @param fragment The Dialog Fragment to Display
 * @param title    The title for the Dialog Fragment
 */
 public void showDialogFragment(DialogFragment fragment, String title) {
     getFragmentManager().beginTransaction().add(fragment, title).commit();
 }

   /**
     * Dismisses the dialog fragment with the given title
     *
     * @param title The title of the Dialog Fragment
     */
    public void dismissDialogFragment(String title) {
        Fragment fragment = getFragmentManager().findFragmentByTag(title);

        if (fragment != null && fragment instanceof DialogFragment) {
            ((DialogFragment) fragment).dismiss();
        }
    }

   /**
     * Returns if the current device is a tablet (600dp+ width)
     *
     * @return
     */
    public boolean isTablet() {
        return mIsTablet;
    }

   /**
     * Returns if the current activity is in landscape orientation
     *
     * @return
     */
    public boolean isLandscape() {
        return mIsLandscape;
    }
```

##[BaseFragment](https://github.com/Kennyc1012/OpenImgur/blob/master/src/main/java/com/kenny/openimgur/fragments/BaseFragment.java)
All fragments must derive from this class. There are no important methods to note for this class, but contains several variables that are helpful in many scenarios.
```java
// Application object that has access to the image loader, SQL object, and Shared Preferences
public OpenImgurApp app;

// The currently logged in user. NULL if not logged in
public ImgurUser user;

// The current theme that is in use for the application
public ImgurTheme theme;
```

These variables can also be found in BaseActivity.

##[BaseGridFragment](https://github.com/Kennyc1012/OpenImgur/blob/master/src/main/java/com/kenny/openimgur/fragments/BaseGridFragment.java)
All fragments that display images in a grid should derive from this class. It handles a lot of the boiler plate code of fetching pages of data from the api and displaying them. This class derives from BaseFragment, so anything from that can be used in this class as well. Important methods are

```java
   // Called after onViewCreated to restore any saved variables. The base class handles all of the data
   // pertaining to the list, current page, items from the list, current position in the list, etc... 
   protected void onRestoreSavedInstance(Bundle savedInstanceState)

   // Returns any additional height needed for the header. Only should be overridden if > 0
   protected int getAdditionalHeaderSpace()
   
   // Called in onDestroyView of the fragment. Used to save any filter settings
   protected abstract void saveFilterSettings()

   // Returns the EventType tied to the Api Request
   public abstract ImgurBusEvent.EventType getEventType()

   // Configures the URL before making the request to the Api
   protected abstract void fetchGallery()

   // Returns the handler used for sending messages in the fragment
   protected abstract ImgurHandler getHandler()

   // Callback when an item is selected from the grid. 
   protected abstract void onItemSelected(int position, ArrayList<ImgurBaseObject> items)

   // Makes the request to the given url
   protected void makeRequest(String url)
```


##[ImgurBaseAdapter](https://github.com/Kennyc1012/OpenImgur/blob/master/src/main/java/com/kenny/openimgur/adapters/ImgurBaseAdapter.java)
All adapters should derive from this class. It has several convenience methods such as ```addItem```, ```removeItem```, ```addItems```, and ```clear```. All methods that alter the items in the adapter automatically call ```notifyDataSetChanged()```. Important methods are 

```java
   // Returns the DisplayImageOptions used for displaying images in the adapter
   protected DisplayImageOptions getDisplayOptions()

   // Displays an image in an image view from the given url
   protected void displayImage(ImageView imageView, String url)

   // Default constructor for the adapter. hasImageLoader MUST be set to true if the adapter
   // will be displaying any images
   public ImgurBaseAdapter(Context context, List<T> collection, boolean hasImageLoader)

   // Any ViewHolder class should derive from this class as it sets the tag and calls the
   // needed methods for Butterknife injections 
   public abstract static class ImgurViewHolder
```

##[ImgurBaseObject](https://github.com/Kennyc1012/OpenImgur/blob/master/src/main/java/com/kenny/openimgur/classes/ImgurBaseObject.java)
Any object used to represent some form of data from Imgur (photos, albums, messages, etc...) must derive from this class. The class contains variables that are common across different data from Imgur (id, votes, link, etc...). The class also implements [Parcelable](http://developer.android.com/reference/android/os/Parcelable.html) so an object can be passed easily between activities throughout the app. Any class extending it should override its ```writeToParcel``` method and have a default constructor which takes in a ```Parcel```. Important methods are
```java
// Returns the unique ID for the object
public String getId()

// Returns the account associated with the object. NULL if no account is found
public String getAccount()

// Returns the delete hash associated with the object
public String getDeleteHash()
```
