# Index

- [Registering Tests](#registering-tests)
- [Queuing Tests](#queuing-tests)
- [Check Macros](#check-macros)
- [Accessing your Data](#accessing-your-data)
- [Named References](#named-references)
- [ImGuiTestContext API](#imguitestcontext-api)

----

Once the Test Engine is setup, most interactions are done via the `ImGuiTextContext` interface.
Refer to [imgui_te_context.h](https://github.com/ocornut/imgui_test_engine/blob/main/imgui_test_engine/imgui_te_context.h) for API and comments.

You may refer to [app_minimal_tests.cpp](https://github.com/ocornut/imgui_test_engine/blob/main/app_minimal/app_minimal_tests.cpp) as a reference for basic tests. You may refer to our test suite [imgui_test_suite/](https://github.com/ocornut/imgui_test_engine/tree/main/imgui_test_suite) for a larger amount of reference code. Please note that our test suite is written primarily with the intent of testing Dear ImGui, not with the intent of providing examples for using the API.

----

### Registering Tests

Tests are registered via the `IM_REGISTER_TEST()` macro.

```cpp
IM_REGISTER_TEST(ImGuiTestEngine* engine, const char* test_category, const char* test_name);
```

(This internally uses `ImGuiTestEngine_RegisterTest()` but we use a macro so we can record the source file/line of tests, making it convenient in the interactive UI to preview test source code. Please always use the macro!)

Registering an example test:

```cpp
t = IM_REGISTER_TEST(e, "demo_tests", "test1");
t->GuiFunc = [](ImGuiTestContext* ctx) // Optionally provide a GUI function in addition to your application GUI
{
    ImGui::Begin("Test Window", NULL, ImGuiWindowFlags_NoSavedSettings);
    ImGui::Text("Hello, automation world");
    ImGui::Button("Click Me");
    if (ImGui::TreeNode("Node"))
    {
        static bool b = false;
        ImGui::Checkbox("Checkbox", &b);
        ImGui::TreePop();
    }
    ImGui::End();
};
t->TestFunc = [](ImGuiTestContext* ctx) // Generally provide a Test function which will drive the test.
{
    ctx->SetRef("Test Window");
    ctx->ItemClick("Click Me");
    ctx->ItemOpen("Node"); // Optional as ItemCheck("Node/Checkbox") can do it automatically
    ctx->ItemCheck("Node/Checkbox");
    ctx->ItemUncheck("Node/Checkbox");
};
```
![demo_test_1](https://user-images.githubusercontent.com/8225057/188597247-82a613d7-5f99-49a4-bac9-8e5879c31583.gif)

----

### Queuing Tests

Once a test has been registered you can use the Test Engine UI (made visible by calling `ImGuiTestEngine_ShowTestEngineWindows()`) to browse, filter and queue tests.

You may also queue tests programmatically by using the `ImGuiTestEngine_QueueTest()` and `ImGuiTestEngine_QueueTests()` functions:

```cpp
// Queue a single test
ImGuiTestEngine_QueueTest(engine, "my_test_name");

// Queue multiple tests
ImGuiTestEngine_QueueTests(engine, ImGuiTestGroup_Unknown, "all"); // Special identifiers to queue all tests
ImGuiTestEngine_QueueTests(engine, ImGuiTestGroup_Unknown, "my_tests_"); // Use filtering/pattern matching
```

About filtering and pattern matching:

- A cuery is composed of one or more comma-separated filter terms optionally prefixed/suffixed with modifiers.
- Available modifiers:
  - '-' prefix excludes tests matched by the term.
  - '^' prefix anchors term matching to the start of the string.
  - '$' suffix anchors term matching to the end of the string.
- Special keywords:
   - "all"   : all tests, no matter what group they are in.
   - "tests" : tests in ImGuiTestGroup_Tests group.
   - "perfs" : tests in ImGuiTestGroup_Perfs group.
- Example queries:
   - ""      : empty query matches no tests.
   - "^nav_" : all tests with name starting with "nav_".
   - "_nav$" : all tests with name ending with "_nav".
   - "-xxx"  : all tests and perfs that do not contain "xxx".
   - "tests,-scroll,-^nav_" : all tests (but no perfs) that do not contain "scroll" in their name and does not start with "nav_".

Note: while we borrowed ^ and $ from regex conventions, we do not support actual regex syntax except for behavior of these two modifiers.

---

### Check Macros

- A failed check will:
  - Output an error and set the test status accordingly.
  - Optionally break in debugger (if `test_io.ConfigBreakOnError` is set).
  - Return from the function (unless `_NORET()` is used).
- The main macro is `IM_CHECK()`, e.g. `IM_CHECK(result == true)`;
- Operator macros are preferred as they will display the VALUE of both operands in the log: `IM_CHECK_EQ()`, `IM_CHECK_NE()`, `IM_CHECK_LT()`, `IM_CHECK_LE()`, `IM_CHECK_GT()`, `IM_CHECK_GE()`.
- Add suffix `_NORET` e.g. `IM_CHECK_NO_RET(result == true);` to prevent the macro from returning from function on failure (which is the default).
- Add suffix `_RETV` e.g. `IM_CHECK_RETV(result == true, -1);` to return a specific error is running from sub-functions.
- Add suffix `_SILENT` e.g. `IM_CHECK_SILENT(window != NULL);` to omit appending to log on lower verbose levels (reduce spam).
- Specialized checks for strings: `IM_CHECK_STR_EQ()`, `IM_CHECK_STR_NE()`.
- Specialized checks for floating point values: `IM_CHECK_FLOAT_EQ_EPS()`, `IM_CHECK_FLOAT_NEAR()`.

```cpp
t = IM_REGISTER_TEST(e, "demo_tests", "always_fail");
t->TestFunc = [](ImGuiTestContext* ctx)
{
    int value = 1;
    IM_CHECK_EQ(value, 2);
};
```
![image](https://user-images.githubusercontent.com/8225057/188620560-ca687395-96e2-4f7b-9060-57f61bff2d00.png)

----

### Accessing your Data

(1)
One solution is to set the `void* UserData` field of the structure `ImGuiTest`:
```cpp
t = IM_REGISTER_TEST(e, "myapp_tests", "test1"); 
t->UserData = (void*)my_app; // Associate application pointer when registering
t->TestFunc = [](ImGuiTestContext* ctx)
{
    MyApp* my_app = (MyApp*)ctx->Test->UserData; // Retrieve application pointer when running.
    [....]
    // access your data however you need, e.g.
    IM_CHECK_EQ(my_app.GetSettings()->GridEnabled, true);
};
```

(2)
Depending on the nature of your tests, you may want to share variables between your application or your GuiFunc and your TestFunc.
This is mostly only ever useful if you are using a GuiFunc (e.g. for testing your own widgets or dialogs independently from your main application).
To do this, you can request the test engine to instantiate a custom structure during the duration of a test running:

```cpp
struct TestVars { int MyInt = 42; };
t = IM_REGISTER_TEST(e, "demo_tests", "test2");
t->SetVarsDataType<TestVars2>();
t->GuiFunc = [](ImGuiTestContext* ctx)
{
    auto& vars = ctx->GetVars<TestVars>();
    ImGui::Begin("Test Window", NULL, ImGuiWindowFlags_NoSavedSettings);
    ImGui::SliderInt("Slider", &vars.MyInt, 0, 1000);
    ImGui::End();
};
t->TestFunc = [](ImGuiTestContext* ctx)
{
    auto& vars = ctx->GetVars<auto>();
    ctx->SetRef("Test Window");

    IM_CHECK_EQ(vars.MyInt, 42); // Check default value
    ctx->ItemInputValue("Slider", 123);
    IM_CHECK_EQ(vars.MyInt, 123); // Check value after our action
};
```

As a convenience, we also provide a structure called `ImGuiTestGenericVars` and always available in `ctx->GenericVars`. The structure hold variety of ready-to-use named fields.

(3)
You can access common widget states via `ctx->ItemIsChecked("my_checkbox")`, `ctx->ItemIsOpened("my_tree_node")` and other status flags emitted by `ctx->ItemInfo()`. Some helpers such as `ctx->ItemSelectAndReadValue()` can extract data by selecting it and copying it into clipboard.

(4)
We are working on a "screen reader" tool to read text and shapes emitted by widgets, so a future possibility would be to read data from the visual output.

----

### Named References

See [[Named References]] page where all nice uses of `ImGuiTestRef` are explained:
```cpp
ctx->SetRef("Window");                      // Set Base Reference
ctx->ItemClick("Button");                   // Relative path
ctx->ItemClick("Node/Item");                // Relative path (composite)
ctx->ItemClick("//Window/Button");          // Absolute path
ctx->ItemClick("//$FOCUSED/Button");        // Relative to focused window
ctx->ItemClick("//Window/List/$$0/Button"); // Encode literal integer in string, for PushID(int)
ctx->ItemClick("//Window/**/Button");       // Wildcard search by full label
ctx->WindowInfo("//Window/Child/SubChild"); // Find child window by short name
```

----

### ImGuiTestContext API

Refer to [imgui_te_context.h](https://github.com/ocornut/imgui_test_engine/blob/main/imgui_test_engine/imgui_te_context.h) 

(TODO)

----

