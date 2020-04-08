## Dependency-
    dependencies {
        implementation 'androidx.viewpager2:viewpager2:1.0.0'
        implementation 'com.google.android.material:material:1.1.0'
    }

## Layout 
    <androidx.viewpager2.widget.ViewPager2
        xmlns:android="http://schemas.android.com/apk/res/android"
        android:id="@+id/pager"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />

## FragmentPagerAdapter 
    Use this when navigating between a fixed, small number of sibling screens.
## FragmentStatePagerAdapter 
    Use this when paging across an unknown number of pages. FragmentStatePagerAdapter optimizes memory usage by destroying fragments as the user navigates away.
