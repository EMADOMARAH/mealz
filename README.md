# Meal category browser

Browse meal categories on a single Android screen backed by TheMealDB.

## Screen previews

The original app screenshot shows the category list populated with meal data.

| [Meal categories](app/src/main/res/layout/category_item.xml) |
| :---: |
| <img src="screenshot/dd.jpg" width="235" alt="Meal categories"> |

## How it works

The ViewModel calls GetMealz, which delegates to a repository. Retrofit requests categories.php. The screen collects StateFlow updates and the adapter binds the results with Glide images. Hilt supplies the dependencies.

**Android / Kotlin** · [MealsViewModel.kt](app/src/main/java/com/emad/omarah/mealz/MealsViewModel.kt) · [GetMealz.kt](domain/src/main/java/com/emad/omarah/domain/usecase/GetMealz.kt) · [MealsRepoImpl.kt](data/src/main/java/com/emad/omarah/data/repo/MealsRepoImpl.kt) · [MealsAdapter.kt](app/src/main/java/com/emad/omarah/mealz/MealsAdapter.kt)

## Run locally

Open the repository root in Android Studio. Install Android SDK Platform 33 for the [app module](app/build.gradle), sync with the included Gradle wrapper and run `app` on a device or emulator running API 21 or later.

## Try it

Load the list online and compare a category name and image with the API response. The endpoint supplies category summaries, so a category row represents a group of meals.
