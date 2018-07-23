We've written some recipes that demonstrate how to solve common problems with ViewPump. Read through them to learn about how everything works together. Cut-and-paste these examples freely; that's what they're for.

## Simulate AppCompat Behavior

When AppCompat's `LayoutInflater` [attempts to inflate](https://github.com/aosp-mirror/platform_frameworks_support/blob/master/v7/appcompat/src/main/java/android/support/v7/app/AppCompatViewInflater.java#L101) a `TextView`, it actually instantiates an `AppCompatTextView` instead. With ViewPump, we can simulate that behavior using a pre-inflation `Interceptor`. Instead of changing the name of the View to inflate, we could also just instantiate an instance of the new View type and return that.

```kotlin
class AppCompatInterceptor : Interceptor {
  override fun intercept(chain: Interceptor.Chain): InflateResult {
    val request = chain.request()
    val viewNameToInflate = viewNameToInflate(request.name())
    return chain.proceed(request.toBuilder().name(viewNameToInflate).build())
  }
    
  private fun viewNameToInflate(requestedViewName: String) = when (requestedViewName) {
    "Button" -> AppCompatButton::class.java.name
    "EditText" -> AppCompatEditText::class.java.name
    "ImageView" -> AppCompatImageView::class.java.name
    "TextView" -> AppCompatTextView::class.java.name
    ...
    else -> requestedViewName
  }
}
```

## Hide Views Without Content Description

In order to encourage more accessible apps, you might consider hiding views with no content description.

```kotlin
class AccessibilityEncouragingInterceptor : Interceptor {
  override fun intercept(chain: Interceptor.Chain): InflateResult {
    val result = chain.proceed(chain.request())
    result.view()?.let { 
      if (it.isClickable && it.contentDescription.isNullOrEmpty()) {
        it.visibility = View.INVISIBLE
      }
    }
    return result
  }
}
```

## Draw Over a View

When some sort of condition is met, you might want to highlight a certain view. This is how you could draw the bounds of all non-`ViewGroup`s.

```kotlin
class ViewBoundsInterceptor : Interceptor {
  override fun intercept(chain: Chain): InflateResult {
    val result = chain.proceed(chain.request())
    result.view()?.let {
      if (it !is ViewGroup) {
        val drawable = ShapeDrawable(RectShape())
        drawable.paint.style = Style.STROKE
        drawable.paint.color = ColorUtils.setAlphaComponent(Color.RED, 190)
        drawable.paint.strokeWidth = 2 * it.resources.displayMetrics.density

        it.viewTreeObserver.addOnPreDrawListener {
          drawable.setBounds(0, 0, it.width, it.height)
          it.overlay.clear()
          it.overlay.add(drawable)
          true
        }
      }
    }
    return result
  }
}
```

## Swap out Assets or Views

The [android-geocities-theme](https://github.com/dvoiss/android-geocities-theme) library makes use of ViewPump to [update the images](https://github.com/dvoiss/android-geocities-theme/blob/master/library/src/main/java/com/dvoiss/geocities/interceptors/ImageViewInterceptor.kt) that are set in `ImageView`s, [blink & scroll text](https://github.com/dvoiss/android-geocities-theme/blob/master/library/src/main/java/com/dvoiss/geocities/interceptors/TextViewInterceptor.kt) in `TextView`s, and [change the background](https://github.com/dvoiss/android-geocities-theme/blob/master/library/src/main/java/com/dvoiss/geocities/interceptors/ContentFrameLayoutInterceptor.kt) of the `ContentFrameLayout`.

## Update Hardcoded Strings with New Text

[Philology](https://github.com/JcMinarro/Philology) uses ViewPump to intercept the view inflation process and reword string resources to dynamically replace strings of your app or provide translations for new languages over-the-air without needing to publish a new release on Google Play.