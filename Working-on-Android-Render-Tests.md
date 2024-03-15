This is an guide that shows how to run and work on the Android render tests.

You can filter the tests to run by passing a flag to the file `platform/android/src/test/render_test_runner.cpp`:

```cpp
std::vector<std::string> arguments = {..., "-f", "background-color/literal"};
```

Try running the `androidRenderTest.app` target.

Once the application quits, use the Device Explorer to navigate to `/data/data/org.maplibre.render_test_runner/files`.

<img width="980" alt="image" src="https://github.com/maplibre/maplibre-native/assets/649392/0dc42d4a-6221-46b6-8352-1eb24d466e91">

Double click `android-render-test-runner-style.html`. Right click on the opened tab and select _Open In > Browser_. You should see that a single render test passed.

<img width="801" alt="image" src="https://github.com/maplibre/maplibre-native/assets/649392/33e88999-7787-492f-afd9-f5a3e3fd61f7">

Now let's edit `metrics/integration/render-tests/background-color/literal/style.json`, change this line:

```
        "background-color": "red"
```

to

```
        "background-color": "yellow"
```

We need to make sure that the new `data.zip` with the data for the render tests is installed on the device. Delete the `metrics` directory and `data.zip` file in the directory we navigated to earlier with the Device Explorer. Rerun the render test app and reload the Device Explorer. When you re-open the HTML file with the results you should now see a failing test:

<img width="685" alt="image" src="https://github.com/maplibre/maplibre-native/assets/649392/303ad75a-cf74-4b8c-927c-c9bd59a79de4">

Now download the `actual.png` in `metrics/integration/render-tests/background-color/literal` with the Device Explorer. Replace the corresponding `expected.png` on your local file system. Delete `metrics` and `data.zip` once more and re-run the app.

<img width="800" alt="image" src="https://github.com/maplibre/maplibre-native/assets/649392/04734c6a-9cf1-489a-b9bb-8d857581261c">

Of we don't want to commit this change. But know you can add and debug Android render tests.