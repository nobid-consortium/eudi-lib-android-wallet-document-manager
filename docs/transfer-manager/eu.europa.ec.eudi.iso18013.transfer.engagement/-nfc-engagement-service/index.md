//[transfer-manager](../../../index.md)/[eu.europa.ec.eudi.iso18013.transfer.engagement](../index.md)/[NfcEngagementService](index.md)

# NfcEngagementService

[androidJvm]\
abstract class [NfcEngagementService](index.md) : HostApduService

Abstract Nfc engagement service.

Implement this class to enable the NFC engagement.

```kotlin
class MyNfcEngagementService : NfcEngagementService() {
  override val transferManager: TransferManager = TransferManagerImpl()
}
```

then add to application manifest file:

```kotlin
<service android:name=".MyNfcEngagementService"
        android:exported="true"
            android:label="@string/nfc_engagement_service_desc"
            android:permission="android.permission.BIND_NFC_SERVICE">
            <intent-filter>
                <action android:name="android.nfc.action.NDEF_DISCOVERED" />
                <action android:name="android.nfc.cardemulation.action.HOST_APDU_SERVICE"/>
            </intent-filter>

            <meta-data
                android:name="android.nfc.cardemulation.host_apdu_service"
                android:resource="@xml/nfc_engagement_apdu_service" />
 </service>
```

You can enable or disable the NFC device engagement in your app by calling the `enable()` and `disable()` methods of the `NfcEngagementService` class.

In the example below, the NFC device engagement is enabled when activity is resumed and disabled when the activity is paused.

```kotlin
import androidx.appcompat.app.AppCompatActivity
import eu.europa.ec.eudi.iso18013.holder.transfer.engagement.NfcEngagementService

class MainActivity : AppCompatActivity() {

  override fun onResume() {
    super.onResume()
    NfcEngagementService.enable(this)
  }

  override fun onPause() {
    super.onPause()
    NfcEngagementService.disable(this)
  }
}
```

Optionally, in the `enable()` method you can define your class that implements `NfcEngagementService`, e.g.:

```kotlin
NfcEngagementService.enable(this, NfcEngagementServiceImpl::class.java)
```

This defines the nfc engagement service to be preferred while this activity is in the foreground.

## Constructors

| | |
|---|---|
| [NfcEngagementService](-nfc-engagement-service.md) | [androidJvm]<br>constructor() |

## Types

| Name | Summary |
|---|---|
| [Companion](-companion/index.md) | [androidJvm]<br>object [Companion](-companion/index.md) |

## Properties

| Name | Summary |
|---|---|
| [transferManager](transfer-manager.md) | [androidJvm]<br>abstract val [transferManager](transfer-manager.md): [TransferManager](../../eu.europa.ec.eudi.iso18013.transfer/-transfer-manager/index.md)<br>Transfer manager |

## Functions

| Name | Summary |
|---|---|
| [bindIsolatedService](index.md#926130332%2FFunctions%2F-360525760) | [androidJvm]<br>open fun [bindIsolatedService](index.md#926130332%2FFunctions%2F-360525760)(p0: Intent, p1: Context.BindServiceFlags, p2: String, p3: Executor, p4: ServiceConnection): Boolean<br>open override fun [bindIsolatedService](index.md#-936523269%2FFunctions%2F-360525760)(p0: Intent, p1: Int, p2: String, p3: Executor, p4: ServiceConnection): Boolean |
| [bindService](index.md#446529550%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [bindService](index.md#446529550%2FFunctions%2F-360525760)(p0: Intent, p1: ServiceConnection, p2: Context.BindServiceFlags): Boolean<br>open override fun [bindService](index.md#2022335150%2FFunctions%2F-360525760)(p0: Intent, p1: ServiceConnection, p2: Int): Boolean<br>open override fun [bindService](index.md#1220120143%2FFunctions%2F-360525760)(p0: Intent, p1: Context.BindServiceFlags, p2: Executor, p3: ServiceConnection): Boolean<br>open override fun [bindService](index.md#-764880913%2FFunctions%2F-360525760)(p0: Intent, p1: Int, p2: Executor, p3: ServiceConnection): Boolean |
| [bindServiceAsUser](index.md#-158488848%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [bindServiceAsUser](index.md#-158488848%2FFunctions%2F-360525760)(p0: Intent, p1: ServiceConnection, p2: Context.BindServiceFlags, p3: UserHandle): Boolean<br>open override fun [bindServiceAsUser](index.md#-365950384%2FFunctions%2F-360525760)(p0: Intent, p1: ServiceConnection, p2: Int, p3: UserHandle): Boolean |
| [checkCallingOrSelfPermission](index.md#-315710025%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [checkCallingOrSelfPermission](index.md#-315710025%2FFunctions%2F-360525760)(p0: String): Int |
| [checkCallingOrSelfUriPermission](index.md#832829402%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [checkCallingOrSelfUriPermission](index.md#832829402%2FFunctions%2F-360525760)(p0: Uri, p1: Int): Int |
| [checkCallingOrSelfUriPermissions](index.md#-1013919811%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [checkCallingOrSelfUriPermissions](index.md#-1013919811%2FFunctions%2F-360525760)(p0: MutableList&lt;Uri&gt;, p1: Int): IntArray |
| [checkCallingPermission](index.md#893466952%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [checkCallingPermission](index.md#893466952%2FFunctions%2F-360525760)(p0: String): Int |
| [checkCallingUriPermission](index.md#1348946283%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [checkCallingUriPermission](index.md#1348946283%2FFunctions%2F-360525760)(p0: Uri, p1: Int): Int |
| [checkCallingUriPermissions](index.md#1966715980%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [checkCallingUriPermissions](index.md#1966715980%2FFunctions%2F-360525760)(p0: MutableList&lt;Uri&gt;, p1: Int): IntArray |
| [checkPermission](index.md#-1698615512%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [checkPermission](index.md#-1698615512%2FFunctions%2F-360525760)(p0: String, p1: Int, p2: Int): Int |
| [checkSelfPermission](index.md#1389999028%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [checkSelfPermission](index.md#1389999028%2FFunctions%2F-360525760)(p0: String): Int |
| [checkUriPermission](index.md#2104701707%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [checkUriPermission](index.md#2104701707%2FFunctions%2F-360525760)(p0: Uri, p1: Int, p2: Int, p3: Int): Int<br>open override fun [checkUriPermission](index.md#1290765996%2FFunctions%2F-360525760)(p0: Uri?, p1: String?, p2: String?, p3: Int, p4: Int, p5: Int): Int |
| [checkUriPermissions](index.md#-1934262484%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [checkUriPermissions](index.md#-1934262484%2FFunctions%2F-360525760)(p0: MutableList&lt;Uri&gt;, p1: Int, p2: Int, p3: Int): IntArray |
| [clearWallpaper](index.md#-1564108334%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [~~clearWallpaper~~](index.md#-1564108334%2FFunctions%2F-360525760)() |
| [createAttributionContext](index.md#1250560058%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [createAttributionContext](index.md#1250560058%2FFunctions%2F-360525760)(p0: String?): Context |
| [createConfigurationContext](index.md#-1154826084%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [createConfigurationContext](index.md#-1154826084%2FFunctions%2F-360525760)(p0: Configuration): Context |
| [createContext](index.md#1358229057%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [createContext](index.md#1358229057%2FFunctions%2F-360525760)(p0: ContextParams): Context |
| [createContextForSplit](index.md#1654585621%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [createContextForSplit](index.md#1654585621%2FFunctions%2F-360525760)(p0: String): Context |
| [createDeviceContext](index.md#-1549365964%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [createDeviceContext](index.md#-1549365964%2FFunctions%2F-360525760)(p0: Int): Context |
| [createDeviceProtectedStorageContext](index.md#-2131343837%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [createDeviceProtectedStorageContext](index.md#-2131343837%2FFunctions%2F-360525760)(): Context |
| [createDisplayContext](index.md#-296982170%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [createDisplayContext](index.md#-296982170%2FFunctions%2F-360525760)(p0: Display): Context |
| [createPackageContext](index.md#212314043%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [createPackageContext](index.md#212314043%2FFunctions%2F-360525760)(p0: String, p1: Int): Context |
| [createWindowContext](index.md#-1685281025%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [createWindowContext](index.md#-1685281025%2FFunctions%2F-360525760)(p0: Int, p1: Bundle?): Context<br>open override fun [createWindowContext](index.md#291506760%2FFunctions%2F-360525760)(p0: Display, p1: Int, p2: Bundle?): Context |
| [databaseList](index.md#-2015717810%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [databaseList](index.md#-2015717810%2FFunctions%2F-360525760)(): Array&lt;String&gt; |
| [deleteDatabase](index.md#1521633731%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [deleteDatabase](index.md#1521633731%2FFunctions%2F-360525760)(p0: String): Boolean |
| [deleteFile](index.md#-1794089596%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [deleteFile](index.md#-1794089596%2FFunctions%2F-360525760)(p0: String): Boolean |
| [deleteSharedPreferences](index.md#-1249690503%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [deleteSharedPreferences](index.md#-1249690503%2FFunctions%2F-360525760)(p0: String): Boolean |
| [enforceCallingOrSelfPermission](index.md#-373876383%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [enforceCallingOrSelfPermission](index.md#-373876383%2FFunctions%2F-360525760)(p0: String, p1: String?) |
| [enforceCallingOrSelfUriPermission](index.md#1996391077%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [enforceCallingOrSelfUriPermission](index.md#1996391077%2FFunctions%2F-360525760)(p0: Uri, p1: Int, p2: String) |
| [enforceCallingPermission](index.md#577330480%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [enforceCallingPermission](index.md#577330480%2FFunctions%2F-360525760)(p0: String, p1: String?) |
| [enforceCallingUriPermission](index.md#370165494%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [enforceCallingUriPermission](index.md#370165494%2FFunctions%2F-360525760)(p0: Uri, p1: Int, p2: String) |
| [enforcePermission](index.md#-1911070116%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [enforcePermission](index.md#-1911070116%2FFunctions%2F-360525760)(p0: String, p1: Int, p2: Int, p3: String?) |
| [enforceUriPermission](index.md#-2129139702%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [enforceUriPermission](index.md#-2129139702%2FFunctions%2F-360525760)(p0: Uri, p1: Int, p2: Int, p3: Int, p4: String)<br>open override fun [enforceUriPermission](index.md#355973580%2FFunctions%2F-360525760)(p0: Uri?, p1: String?, p2: String?, p3: Int, p4: Int, p5: Int, p6: String?) |
| [fileList](index.md#1346241261%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [fileList](index.md#1346241261%2FFunctions%2F-360525760)(): Array&lt;String&gt; |
| [getApplication](index.md#1881791868%2FFunctions%2F-360525760) | [androidJvm]<br>fun [getApplication](index.md#1881791868%2FFunctions%2F-360525760)(): Application |
| [getApplicationContext](index.md#720574270%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getApplicationContext](index.md#720574270%2FFunctions%2F-360525760)(): Context |
| [getApplicationInfo](index.md#875309695%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getApplicationInfo](index.md#875309695%2FFunctions%2F-360525760)(): ApplicationInfo |
| [getAssets](index.md#929224314%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getAssets](index.md#929224314%2FFunctions%2F-360525760)(): AssetManager |
| [getAttributionSource](index.md#745115299%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getAttributionSource](index.md#745115299%2FFunctions%2F-360525760)(): AttributionSource |
| [getAttributionTag](index.md#-2059689374%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getAttributionTag](index.md#-2059689374%2FFunctions%2F-360525760)(): String? |
| [getBaseContext](index.md#1836627711%2FFunctions%2F-360525760) | [androidJvm]<br>open fun [getBaseContext](index.md#1836627711%2FFunctions%2F-360525760)(): Context |
| [getCacheDir](index.md#-803358382%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getCacheDir](index.md#-803358382%2FFunctions%2F-360525760)(): File |
| [getClassLoader](index.md#1242041746%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getClassLoader](index.md#1242041746%2FFunctions%2F-360525760)(): ClassLoader |
| [getCodeCacheDir](index.md#1138511077%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getCodeCacheDir](index.md#1138511077%2FFunctions%2F-360525760)(): File |
| [getColor](index.md#1612713529%2FFunctions%2F-360525760) | [androidJvm]<br>fun [getColor](index.md#1612713529%2FFunctions%2F-360525760)(p0: Int): Int |
| [getColorStateList](index.md#49622702%2FFunctions%2F-360525760) | [androidJvm]<br>fun [getColorStateList](index.md#49622702%2FFunctions%2F-360525760)(p0: Int): ColorStateList |
| [getContentResolver](index.md#-1924753378%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getContentResolver](index.md#-1924753378%2FFunctions%2F-360525760)(): ContentResolver |
| [getDatabasePath](index.md#1182335943%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getDatabasePath](index.md#1182335943%2FFunctions%2F-360525760)(p0: String): File |
| [getDataDir](index.md#666732474%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getDataDir](index.md#666732474%2FFunctions%2F-360525760)(): File |
| [getDeviceId](index.md#1895269292%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getDeviceId](index.md#1895269292%2FFunctions%2F-360525760)(): Int |
| [getDir](index.md#264472777%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getDir](index.md#264472777%2FFunctions%2F-360525760)(p0: String, p1: Int): File |
| [getDisplay](index.md#488073307%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getDisplay](index.md#488073307%2FFunctions%2F-360525760)(): Display? |
| [getDrawable](index.md#-953197380%2FFunctions%2F-360525760) | [androidJvm]<br>fun [getDrawable](index.md#-953197380%2FFunctions%2F-360525760)(p0: Int): Drawable? |
| [getExternalCacheDir](index.md#544398023%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getExternalCacheDir](index.md#544398023%2FFunctions%2F-360525760)(): File? |
| [getExternalCacheDirs](index.md#1262724320%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getExternalCacheDirs](index.md#1262724320%2FFunctions%2F-360525760)(): Array&lt;File&gt; |
| [getExternalFilesDir](index.md#-1987272293%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getExternalFilesDir](index.md#-1987272293%2FFunctions%2F-360525760)(p0: String?): File? |
| [getExternalFilesDirs](index.md#-2070683431%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getExternalFilesDirs](index.md#-2070683431%2FFunctions%2F-360525760)(p0: String): Array&lt;File&gt; |
| [getExternalMediaDirs](index.md#1078368190%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getExternalMediaDirs](index.md#1078368190%2FFunctions%2F-360525760)(): Array&lt;File&gt; |
| [getFilesDir](index.md#-2018610489%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getFilesDir](index.md#-2018610489%2FFunctions%2F-360525760)(): File |
| [getFileStreamPath](index.md#-1523976920%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getFileStreamPath](index.md#-1523976920%2FFunctions%2F-360525760)(p0: String): File |
| [getForegroundServiceType](index.md#857055552%2FFunctions%2F-360525760) | [androidJvm]<br>fun [getForegroundServiceType](index.md#857055552%2FFunctions%2F-360525760)(): Int |
| [getMainExecutor](index.md#1205639281%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getMainExecutor](index.md#1205639281%2FFunctions%2F-360525760)(): Executor |
| [getMainLooper](index.md#400244339%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getMainLooper](index.md#400244339%2FFunctions%2F-360525760)(): Looper |
| [getNoBackupFilesDir](index.md#1811406884%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getNoBackupFilesDir](index.md#1811406884%2FFunctions%2F-360525760)(): File |
| [getObbDir](index.md#252787007%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getObbDir](index.md#252787007%2FFunctions%2F-360525760)(): File |
| [getObbDirs](index.md#812717416%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getObbDirs](index.md#812717416%2FFunctions%2F-360525760)(): Array&lt;File&gt; |
| [getOpPackageName](index.md#-814243443%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getOpPackageName](index.md#-814243443%2FFunctions%2F-360525760)(): String |
| [getPackageCodePath](index.md#-1681869883%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getPackageCodePath](index.md#-1681869883%2FFunctions%2F-360525760)(): String |
| [getPackageManager](index.md#224992758%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getPackageManager](index.md#224992758%2FFunctions%2F-360525760)(): PackageManager |
| [getPackageName](index.md#-1158183924%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getPackageName](index.md#-1158183924%2FFunctions%2F-360525760)(): String |
| [getPackageResourcePath](index.md#512700484%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getPackageResourcePath](index.md#512700484%2FFunctions%2F-360525760)(): String |
| [getParams](index.md#-417920553%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getParams](index.md#-417920553%2FFunctions%2F-360525760)(): ContextParams? |
| [getResources](index.md#464732248%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getResources](index.md#464732248%2FFunctions%2F-360525760)(): Resources |
| [getSharedPreferences](index.md#1470789827%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getSharedPreferences](index.md#1470789827%2FFunctions%2F-360525760)(p0: String, p1: Int): SharedPreferences |
| [getString](index.md#-1083071447%2FFunctions%2F-360525760) | [androidJvm]<br>fun [getString](index.md#-1083071447%2FFunctions%2F-360525760)(p0: Int): String<br>fun [getString](index.md#1906424039%2FFunctions%2F-360525760)(p0: Int, vararg p1: Any): String |
| [getSystemService](index.md#-1033418729%2FFunctions%2F-360525760) | [androidJvm]<br>fun &lt;[T](index.md#-1033418729%2FFunctions%2F-360525760) : Any&gt; [getSystemService](index.md#-1033418729%2FFunctions%2F-360525760)(p0: Class&lt;[T](index.md#-1033418729%2FFunctions%2F-360525760)&gt;): [T](index.md#-1033418729%2FFunctions%2F-360525760)<br>open override fun [getSystemService](index.md#-1204794803%2FFunctions%2F-360525760)(p0: String): Any |
| [getSystemServiceName](index.md#-1607307550%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getSystemServiceName](index.md#-1607307550%2FFunctions%2F-360525760)(p0: Class&lt;*&gt;): String? |
| [getText](index.md#-1417941683%2FFunctions%2F-360525760) | [androidJvm]<br>fun [getText](index.md#-1417941683%2FFunctions%2F-360525760)(p0: Int): CharSequence |
| [getTheme](index.md#-1761986252%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [getTheme](index.md#-1761986252%2FFunctions%2F-360525760)(): Resources.Theme |
| [getWallpaper](index.md#-721579237%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [~~getWallpaper~~](index.md#-721579237%2FFunctions%2F-360525760)(): Drawable |
| [getWallpaperDesiredMinimumHeight](index.md#-662155776%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [~~getWallpaperDesiredMinimumHeight~~](index.md#-662155776%2FFunctions%2F-360525760)(): Int |
| [getWallpaperDesiredMinimumWidth](index.md#295343597%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [~~getWallpaperDesiredMinimumWidth~~](index.md#295343597%2FFunctions%2F-360525760)(): Int |
| [grantUriPermission](index.md#715282874%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [grantUriPermission](index.md#715282874%2FFunctions%2F-360525760)(p0: String, p1: Uri, p2: Int) |
| [isDeviceProtectedStorage](index.md#1565618010%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [isDeviceProtectedStorage](index.md#1565618010%2FFunctions%2F-360525760)(): Boolean |
| [isRestricted](index.md#-1776278686%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [isRestricted](index.md#-1776278686%2FFunctions%2F-360525760)(): Boolean |
| [isUiContext](index.md#2131014658%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [isUiContext](index.md#2131014658%2FFunctions%2F-360525760)(): Boolean |
| [moveDatabaseFrom](index.md#-1531556325%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [moveDatabaseFrom](index.md#-1531556325%2FFunctions%2F-360525760)(p0: Context, p1: String): Boolean |
| [moveSharedPreferencesFrom](index.md#-336755131%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [moveSharedPreferencesFrom](index.md#-336755131%2FFunctions%2F-360525760)(p0: Context, p1: String): Boolean |
| [notifyUnhandled](index.md#608345424%2FFunctions%2F-360525760) | [androidJvm]<br>fun [notifyUnhandled](index.md#608345424%2FFunctions%2F-360525760)() |
| [obtainStyledAttributes](index.md#1790084466%2FFunctions%2F-360525760) | [androidJvm]<br>fun [obtainStyledAttributes](index.md#1790084466%2FFunctions%2F-360525760)(p0: IntArray): TypedArray<br>fun [obtainStyledAttributes](index.md#-1642243463%2FFunctions%2F-360525760)(p0: AttributeSet?, p1: IntArray): TypedArray<br>fun [obtainStyledAttributes](index.md#-1436889597%2FFunctions%2F-360525760)(p0: Int, p1: IntArray): TypedArray<br>fun [obtainStyledAttributes](index.md#1344552345%2FFunctions%2F-360525760)(p0: AttributeSet?, p1: IntArray, p2: Int, p3: Int): TypedArray |
| [onBind](index.md#-313767196%2FFunctions%2F-360525760) | [androidJvm]<br>override fun [onBind](index.md#-313767196%2FFunctions%2F-360525760)(p0: Intent): IBinder? |
| [onConfigurationChanged](index.md#-26093835%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [onConfigurationChanged](index.md#-26093835%2FFunctions%2F-360525760)(p0: Configuration) |
| [onCreate](on-create.md) | [androidJvm]<br>open override fun [onCreate](on-create.md)() |
| [onDeactivated](on-deactivated.md) | [androidJvm]<br>open override fun [onDeactivated](on-deactivated.md)(reason: Int) |
| [onDestroy](index.md#392042185%2FFunctions%2F-360525760) | [androidJvm]<br>open fun [onDestroy](index.md#392042185%2FFunctions%2F-360525760)() |
| [onLowMemory](index.md#914780206%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [onLowMemory](index.md#914780206%2FFunctions%2F-360525760)() |
| [onRebind](index.md#1824585879%2FFunctions%2F-360525760) | [androidJvm]<br>open fun [onRebind](index.md#1824585879%2FFunctions%2F-360525760)(p0: Intent) |
| [onStart](index.md#-886123252%2FFunctions%2F-360525760) | [androidJvm]<br>open fun [~~onStart~~](index.md#-886123252%2FFunctions%2F-360525760)(p0: Intent, p1: Int) |
| [onStartCommand](index.md#-1759072834%2FFunctions%2F-360525760) | [androidJvm]<br>open fun [onStartCommand](index.md#-1759072834%2FFunctions%2F-360525760)(p0: Intent, p1: Int, p2: Int): Int |
| [onTaskRemoved](index.md#1414326104%2FFunctions%2F-360525760) | [androidJvm]<br>open fun [onTaskRemoved](index.md#1414326104%2FFunctions%2F-360525760)(p0: Intent) |
| [onTimeout](index.md#733858400%2FFunctions%2F-360525760) | [androidJvm]<br>open fun [onTimeout](index.md#733858400%2FFunctions%2F-360525760)(p0: Int) |
| [onTrimMemory](index.md#-572197262%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [onTrimMemory](index.md#-572197262%2FFunctions%2F-360525760)(p0: Int) |
| [onUnbind](index.md#-1324451215%2FFunctions%2F-360525760) | [androidJvm]<br>open fun [onUnbind](index.md#-1324451215%2FFunctions%2F-360525760)(p0: Intent): Boolean |
| [openFileInput](index.md#-436133483%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [openFileInput](index.md#-436133483%2FFunctions%2F-360525760)(p0: String): FileInputStream |
| [openFileOutput](index.md#-1288028519%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [openFileOutput](index.md#-1288028519%2FFunctions%2F-360525760)(p0: String, p1: Int): FileOutputStream |
| [openOrCreateDatabase](index.md#-352848248%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [openOrCreateDatabase](index.md#-352848248%2FFunctions%2F-360525760)(p0: String, p1: Int, p2: SQLiteDatabase.CursorFactory): SQLiteDatabase<br>open override fun [openOrCreateDatabase](index.md#1846808329%2FFunctions%2F-360525760)(p0: String, p1: Int, p2: SQLiteDatabase.CursorFactory, p3: DatabaseErrorHandler?): SQLiteDatabase |
| [peekWallpaper](index.md#-1166010676%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [~~peekWallpaper~~](index.md#-1166010676%2FFunctions%2F-360525760)(): Drawable |
| [processCommandApdu](process-command-apdu.md) | [androidJvm]<br>open override fun [processCommandApdu](process-command-apdu.md)(commandApdu: ByteArray, extras: Bundle?): ByteArray |
| [registerComponentCallbacks](index.md#-995892082%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [registerComponentCallbacks](index.md#-995892082%2FFunctions%2F-360525760)(p0: ComponentCallbacks) |
| [registerDeviceIdChangeListener](index.md#221277319%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [registerDeviceIdChangeListener](index.md#221277319%2FFunctions%2F-360525760)(p0: Executor, p1: IntConsumer) |
| [registerReceiver](index.md#369060837%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [registerReceiver](index.md#369060837%2FFunctions%2F-360525760)(p0: BroadcastReceiver?, p1: IntentFilter): Intent?<br>open override fun [registerReceiver](index.md#180699224%2FFunctions%2F-360525760)(p0: BroadcastReceiver?, p1: IntentFilter, p2: Int): Intent?<br>open override fun [registerReceiver](index.md#1896280668%2FFunctions%2F-360525760)(p0: BroadcastReceiver?, p1: IntentFilter, p2: String?, p3: Handler?): Intent?<br>open override fun [registerReceiver](index.md#-444475007%2FFunctions%2F-360525760)(p0: BroadcastReceiver?, p1: IntentFilter, p2: String?, p3: Handler?, p4: Int): Intent? |
| [removeStickyBroadcast](index.md#-1734837009%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [~~removeStickyBroadcast~~](index.md#-1734837009%2FFunctions%2F-360525760)(p0: Intent) |
| [removeStickyBroadcastAsUser](index.md#588277431%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [~~removeStickyBroadcastAsUser~~](index.md#588277431%2FFunctions%2F-360525760)(p0: Intent, p1: UserHandle) |
| [revokeSelfPermissionOnKill](index.md#71314554%2FFunctions%2F-360525760) | [androidJvm]<br>open fun [revokeSelfPermissionOnKill](index.md#71314554%2FFunctions%2F-360525760)(p0: String) |
| [revokeSelfPermissionsOnKill](index.md#-1222544766%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [revokeSelfPermissionsOnKill](index.md#-1222544766%2FFunctions%2F-360525760)(p0: MutableCollection&lt;String&gt;) |
| [revokeUriPermission](index.md#-1459364395%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [revokeUriPermission](index.md#-1459364395%2FFunctions%2F-360525760)(p0: Uri, p1: Int)<br>open override fun [revokeUriPermission](index.md#-401097840%2FFunctions%2F-360525760)(p0: String, p1: Uri, p2: Int) |
| [sendBroadcast](index.md#689861098%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [sendBroadcast](index.md#689861098%2FFunctions%2F-360525760)(p0: Intent)<br>open override fun [sendBroadcast](index.md#281415540%2FFunctions%2F-360525760)(p0: Intent, p1: String?)<br>open override fun [sendBroadcast](index.md#839382041%2FFunctions%2F-360525760)(p0: Intent, p1: String?, p2: Bundle?) |
| [sendBroadcastAsUser](index.md#288711986%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [sendBroadcastAsUser](index.md#288711986%2FFunctions%2F-360525760)(p0: Intent, p1: UserHandle)<br>open override fun [sendBroadcastAsUser](index.md#546382636%2FFunctions%2F-360525760)(p0: Intent, p1: UserHandle, p2: String?) |
| [sendBroadcastWithMultiplePermissions](index.md#298882104%2FFunctions%2F-360525760) | [androidJvm]<br>open fun [sendBroadcastWithMultiplePermissions](index.md#298882104%2FFunctions%2F-360525760)(p0: Intent, p1: Array&lt;String&gt;) |
| [sendOrderedBroadcast](index.md#-2119529981%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [sendOrderedBroadcast](index.md#-2119529981%2FFunctions%2F-360525760)(p0: Intent, p1: String?)<br>open override fun [sendOrderedBroadcast](index.md#842266922%2FFunctions%2F-360525760)(p0: Intent, p1: String?, p2: Bundle?)<br>open override fun [sendOrderedBroadcast](index.md#2070291024%2FFunctions%2F-360525760)(p0: Intent, p1: String?, p2: BroadcastReceiver?, p3: Handler?, p4: Int, p5: String?, p6: Bundle?)<br>open override fun [sendOrderedBroadcast](index.md#165974519%2FFunctions%2F-360525760)(p0: Intent, p1: String?, p2: Bundle?, p3: BroadcastReceiver?, p4: Handler?, p5: Int, p6: String?, p7: Bundle?)<br>open override fun [sendOrderedBroadcast](index.md#-1131561336%2FFunctions%2F-360525760)(p0: Intent, p1: String?, p2: String?, p3: BroadcastReceiver?, p4: Handler?, p5: Int, p6: String?, p7: Bundle?)<br>open fun [sendOrderedBroadcast](index.md#1922483713%2FFunctions%2F-360525760)(p0: Intent, p1: Int, p2: String?, p3: String?, p4: BroadcastReceiver?, p5: Handler?, p6: String?, p7: Bundle?, p8: Bundle?) |
| [sendOrderedBroadcastAsUser](index.md#1495784840%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [sendOrderedBroadcastAsUser](index.md#1495784840%2FFunctions%2F-360525760)(p0: Intent, p1: UserHandle, p2: String?, p3: BroadcastReceiver?, p4: Handler?, p5: Int, p6: String?, p7: Bundle?) |
| [sendResponseApdu](index.md#-403200637%2FFunctions%2F-360525760) | [androidJvm]<br>fun [sendResponseApdu](index.md#-403200637%2FFunctions%2F-360525760)(p0: ByteArray) |
| [sendStickyBroadcast](index.md#112235123%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [~~sendStickyBroadcast~~](index.md#112235123%2FFunctions%2F-360525760)(p0: Intent)<br>open override fun [~~sendStickyBroadcast~~](index.md#-118572358%2FFunctions%2F-360525760)(p0: Intent, p1: Bundle?) |
| [sendStickyBroadcastAsUser](index.md#-669462981%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [~~sendStickyBroadcastAsUser~~](index.md#-669462981%2FFunctions%2F-360525760)(p0: Intent, p1: UserHandle) |
| [sendStickyOrderedBroadcast](index.md#758100831%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [~~sendStickyOrderedBroadcast~~](index.md#758100831%2FFunctions%2F-360525760)(p0: Intent, p1: BroadcastReceiver?, p2: Handler?, p3: Int, p4: String?, p5: Bundle?) |
| [sendStickyOrderedBroadcastAsUser](index.md#1135629991%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [~~sendStickyOrderedBroadcastAsUser~~](index.md#1135629991%2FFunctions%2F-360525760)(p0: Intent, p1: UserHandle, p2: BroadcastReceiver?, p3: Handler?, p4: Int, p5: String?, p6: Bundle?) |
| [setTheme](index.md#1324511966%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [setTheme](index.md#1324511966%2FFunctions%2F-360525760)(p0: Int) |
| [setWallpaper](index.md#-2108598200%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [~~setWallpaper~~](index.md#-2108598200%2FFunctions%2F-360525760)(p0: Bitmap)<br>open override fun [~~setWallpaper~~](index.md#-659870931%2FFunctions%2F-360525760)(p0: InputStream) |
| [startActivities](index.md#-1771892602%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [startActivities](index.md#-1771892602%2FFunctions%2F-360525760)(p0: Array&lt;Intent&gt;)<br>open override fun [startActivities](index.md#-259889721%2FFunctions%2F-360525760)(p0: Array&lt;Intent&gt;, p1: Bundle?) |
| [startActivity](index.md#901188466%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [startActivity](index.md#901188466%2FFunctions%2F-360525760)(p0: Intent)<br>open override fun [startActivity](index.md#114936667%2FFunctions%2F-360525760)(p0: Intent, p1: Bundle?) |
| [startForeground](index.md#-798229909%2FFunctions%2F-360525760) | [androidJvm]<br>fun [startForeground](index.md#-798229909%2FFunctions%2F-360525760)(p0: Int, p1: Notification)<br>fun [startForeground](index.md#1703969298%2FFunctions%2F-360525760)(p0: Int, p1: Notification, p2: Int) |
| [startForegroundService](index.md#-291854073%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [startForegroundService](index.md#-291854073%2FFunctions%2F-360525760)(p0: Intent): ComponentName? |
| [startInstrumentation](index.md#-1028122110%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [startInstrumentation](index.md#-1028122110%2FFunctions%2F-360525760)(p0: ComponentName, p1: String?, p2: Bundle?): Boolean |
| [startIntentSender](index.md#-1854061746%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [startIntentSender](index.md#-1854061746%2FFunctions%2F-360525760)(p0: IntentSender, p1: Intent?, p2: Int, p3: Int, p4: Int)<br>open override fun [startIntentSender](index.md#1836477951%2FFunctions%2F-360525760)(p0: IntentSender, p1: Intent?, p2: Int, p3: Int, p4: Int, p5: Bundle?) |
| [startService](index.md#1648257764%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [startService](index.md#1648257764%2FFunctions%2F-360525760)(p0: Intent): ComponentName? |
| [stopForeground](index.md#1605916310%2FFunctions%2F-360525760) | [androidJvm]<br>fun [~~stopForeground~~](index.md#1605916310%2FFunctions%2F-360525760)(p0: Boolean)<br>fun [stopForeground](index.md#-1662469777%2FFunctions%2F-360525760)(p0: Int) |
| [stopSelf](index.md#-388277144%2FFunctions%2F-360525760) | [androidJvm]<br>fun [stopSelf](index.md#-388277144%2FFunctions%2F-360525760)()<br>fun [stopSelf](index.md#1063711750%2FFunctions%2F-360525760)(p0: Int) |
| [stopSelfResult](index.md#-860745111%2FFunctions%2F-360525760) | [androidJvm]<br>fun [stopSelfResult](index.md#-860745111%2FFunctions%2F-360525760)(p0: Int): Boolean |
| [stopService](index.md#784453104%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [stopService](index.md#784453104%2FFunctions%2F-360525760)(p0: Intent): Boolean |
| [unbindService](index.md#391044623%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [unbindService](index.md#391044623%2FFunctions%2F-360525760)(p0: ServiceConnection) |
| [unregisterComponentCallbacks](index.md#-151730923%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [unregisterComponentCallbacks](index.md#-151730923%2FFunctions%2F-360525760)(p0: ComponentCallbacks) |
| [unregisterDeviceIdChangeListener](index.md#-1253598297%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [unregisterDeviceIdChangeListener](index.md#-1253598297%2FFunctions%2F-360525760)(p0: IntConsumer) |
| [unregisterReceiver](index.md#1949248458%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [unregisterReceiver](index.md#1949248458%2FFunctions%2F-360525760)(p0: BroadcastReceiver) |
| [updateServiceGroup](index.md#178246991%2FFunctions%2F-360525760) | [androidJvm]<br>open override fun [updateServiceGroup](index.md#178246991%2FFunctions%2F-360525760)(p0: ServiceConnection, p1: Int, p2: Int) |
