## Profile Logic 🚀
### Goals 🏈 
* Create a profile
* Get a profile
### Usage
#### Creating a profile
Once you have taken all the credentials from user create a profile logic instance and call this method with the profile object as a only parameter.
```java
public void createProfile(Profile profile) {
        this.profilePersistence.create(profile);
    }
```

#### Getting a profile
This is a async method with listener, the listed 2 methods below is the how you will retrieve the profile. Once you call getProfile with the uid of the currently logged in used it will return you an instance of itself. to which you will latch a listener and implement the methods of the listeners. OnSuccess you will receive the data.

```java
    public ProfileLogic getProfile(String uid) {
        ((ProfilePersistence)this.profilePersistence.read(uid)).addOnProfileReadCompleteListener(new OnReadCompleteListener() {
            @Override
            public void onSuccess(@NonNull Model model) {
                if (model instanceof Profile) {
                    Log.d(TAG, ((Profile)model).toString());
                    if (profileGetListener != null) {
                        profileGetListener.onSuccess((Profile) model);
                    } else {
                        Log.d(TAG, "Null listener given");
                    }
                }
            }


            @Override
            public void onFailure() {
                Log.d(TAG, "No data was retrieved");
            }
        });
        return this;
    }


    public void addOnProfileGetListener(OnProfileGetListener onProfileGetListener) {
        this.profileGetListener = onProfileGetListener;
    }
```
> An example on how to get the profile:
suppose we have and uid = `Ur3FjKL2B34OeMn#oOHeRCKL209`
Hence you will call the getProfile in the following way:
```java
ProfileLogic.getInstance().getProfile(uid).addOnProfileGetListener(new OnProfileGetListener() {
            @Override
            public void onSuccess(@NonNull Profile profile) {
                // use the retrieved profile however you like
            }
            @Override
            public void onFailure() {
                System.out.println("Failed to read Profile");
            }
        });
```

#### Enable local persistence
It helps with apps offline data availability.

```java
    public void enableLocalPersistence(){
        profilePersistence.setLocalPersistenceEnabled(true);
    }
```
> Also you can turn it off using disableLocalPersistenceRefresh. By default it is disabled.

```java
    public void disableLocalPersistence(){
        profilePersistence.setLocalPersistenceEnabled(false);
    }
```
#### Enable local persistence refresh
It will automatically refresh the data stored locally, so you are always getting the updated data.
```java
    public void enableLocalPersistenceRefresh(){
        profilePersistence.setPersistenceSync(true);
    }
```
> Also you can turn it off using disableLocalPersistenceRefresh. By default it is disabled.
```java
    public void disableLocalPersistenceRefresh(){
        profilePersistence.setPersistenceSync(false);
    }
```
## Share Logic 🚀
### Goals 🏈 
* Create a connection with other people
* Get all the connection
#### Create a connection
When you scan a QR code you should call this method to store the data in the database.
You call this method as follows: 
With the current profile once you create a ShareLogic instance using getInstance method. You can call createConnection with the scanned uid as string.
```java
ShareLogic.getInstance(profile).createConnection(uid)
```
#### Get all connections

> Being an sync method it is similar to get profile
When you have the profile of the currently active user, the profile object should have an array list with profiles. Those are the connections. Those profile objets in the list will have only UID filled initialized from profile mapping. But other fields are obtained via this call. (If it wasn't obvious, connections are the people whose cards a user has obtained)

```java
public ShareLogic getConnections() {
        ArrayList<Profile> profiles = new ArrayList<>();
        ((ConnectionPersistence)this.connectionPersistence.read()).addOnCompleteListener(new OnReadCompleteListener() {
            @Override
            public void onSuccess(@NonNull Model model) {
                if (connectionsGetListener != null)
                    connectionsGetListener.onSuccess((Profile)model);
                profiles.add((Profile)model);
                if (profiles.size() == profile.getConnections().size() && connectionsGetListener != null){
                    connectionsGetListener.onAllReadSuccess(profiles);
                }
            }

            @Override
            public void onFailure() {

            }
        });
        return this;
    }
```
As you can see it is slimly different, it calls two separate callback `onSuccess` and `onAllReadSuccess`. The first one is called when it gets a connection profile, i.e. for 5 profiles it will be called 5 times, and the second one `onAllReadSuccess` is called when all the whole list is retrieved so we will call the method `onAllReadSuccess` with a list of profile.

> Probable implementations: If you want to do asynchronously, i.e. as one profile is retrieved show it, when the second one comes then add it to the existing list, then use the `onSuccess` else if you want to wait for the whole list to be retrieved do so in `onAllReadSuccess`.




***
Author: Abir Sakib