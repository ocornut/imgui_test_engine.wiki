# Dear ImGui Tests/Automation Engine

### Foreword

This is a work-in-progress feature, it is expected that some API will change over time. See [Changelog](https://github.com/ocornut/imgui_test_engine/blob/main/docs/CHANGELOG.txt).

### Features

- Automate/script interaction with Dear ImGui apps.
- Can run with rendering on, or headless.
- Can run at simulated human speed or at maximum speed (mouse teleport, etc.).
- Interface to manually browse and execute tests, view logs, etc.
- Can export screenshots and gifs.
- Performance tool helpers to record performance metrics and browse them.

### Examples

- [app_minimal/](https://github.com/ocornut/imgui_test_engine/tree/main/app_minimal) is a simple application showcasing how to integrate the test engine in your project.
- [imgui_tests/](https://github.com/ocornut/imgui_test_engine/tree/main/imgui_tests) is used to test the Dear ImGui library itself. It may be useful as a reference of how to write tests.

### My first test

```cpp
void RegisterTests(ImGuiTestEngine* e)
{
    ImGuiTest* t = IM_REGISTER_TEST(e, "demo_tests", "test1");
    t->GuiFunc = [](ImGuiTestContext* ctx)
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
    t->TestFunc = [](ImGuiTestContext* ctx)
    {
        ctx->SetRef("Test Window");
        ctx->ItemClick("Click Me");
        ctx->ItemOpen("Node");
        ctx->ItemCheck("Node/Checkbox");
        ctx->ItemUncheck("Node/Checkbox");
    };
}
```

### How it works: Overview

**The Test Engine generally attempts to simulate end-user inputs.** 
<BR>It does so by writing to the ImGuiIO structure in ImGui::NewFrame(). 
Some functions do take the liberty to use internal api to alter state, but the intent is to try to reduce those to a minimum.

**Tests may be comprised of a "GuiFunc" and/or "TestFunc". Either are optional.** 
- When writing tests for Dear ImGui itself, the tests will often use both "GuiFunc" and "TestFunc".
- When writing tests for your own application, your tests will generally only use "TestFunc".
- **GuiFunc** = run every frame to submit Dear ImGui contents. When testing your own application, you may not need a GuiFunc at all, as you will test the GUI already exposed by your application. The GuiFunc is mainly useful if you need to test adhoc pieces of GUI. The test suite for Dear ImGui uses GuiFuncs a lot but you may never need one yourself.
- **TestFunc** = this is the driver code to script interactions. Actions are currently exposed via a C++ API in the `ImGuiTestContext` class. The TestFunc runs on what is essentially a coroutine. Actions will frequently "yield" the coroutine, returning execution to your main thread. The coroutine will NEVER run in parallel with your main thread: they'll be always waiting each others using a mutex. The coroutine generally only runs a few lines of user code before returning execution to the main thread. Using a coroutine makes writing tests easier. 

We can imagine in the future that the `ImGuiTestContext` API can be formalized as a language agnostic API with a dedicated file format able to store and express tests.

### Getting Started

**Try It!**

Before anything, build and run the imgui_tests/ app to get a feel of things.

**Building into your App**

- Link your app with all source files in `imgui_test_engine/` and `imgui_test_engine/third_party/`.
- Add to your config file '#include "imgui_te_imconfig.h' or add equivalent configuration directives.
- If you have a custom `IM_ASSERT()` macros, have it call `IM_TEST_ENGINE_ASSERT()`. See `imgui_te_imconfig.h` for references.
- Optionally: `#define IMGUI_TEST_ENGINE_ENABLE_IMPLOT 1` is in your configuration file to add plotting of performance tests. You need to prvide your own copy of implot (imgui_tests/ embeds one, but not imgui_test_engine/ itself).
- You need to provide an implementation for `ImGuiTestCoroutineInterface` or you may `#define IMGUI_TEST_ENGINE_ENABLE_COROUTINE_STDTHREAD_IMPL 1` in your configuration file to use a default implementation using `std::thread`. We use `std::thread` as convenience because it is highly portable nowadays (more so than coroutine implementation). 
- Other configuration options are runtime, by poking in the ImGuiTestEngineIO structure.

**Initialization**
```cpp
// Initialize Dear ImGui and related backends
ImGui::CreateContext();
[...]

// Initialize Test Engine
ImGuiTestEngine* engine = ImGuiTestEngine_CreateContext(ImGui::GetCurrentContext());
ImGuiTestEngineIO& test_io = ImGuiTestEngine_GetIO(engine);
test_io.ConfigVerboseLevel = ImGuiTestVerboseLevel_Info;
test_io.ConfigVerboseLevelOnError = ImGuiTestVerboseLevel_Debug;
[...]

// Register Tests
RegisterMyTests(engine);

// Start test engine
ImGuiTestEngine_Start(engine);

// Optional: use default crash handler. You may use your own crash handler and call ImGuiTestEngine_CrashHandler() from it.
ImGuiTestEngine_InstallCrashHandler();
```

**Shutdown**

```cpp
// May block until TestFunc thread/coroutine joins
ImGuiTestEngine_Stop(engine);

// We shutdown the Dear ImGui context _before_ the test engine context, so .ini data may be saved.
ImGui::DestroyContext();
ImGuiTestEngine_ShutdownContext(engine);
```

**Main loop**
```cpp
while (app_running)
{
   [...]
   // This will automatically call ImGuiTestEngine_PreNewFrame() to override user inputs when automation is active.
   // This will automatically call ImGuiTestEngine_PostNewFrame() to new GuiFunc() and TestFunc() when active.
   ImGui::NewFrame();
   [...]

   // Optionally: show test engine UI
   ImGuiTestEngine_ShowTestEngineWindows();

   // Rendering
   my_rendering_backend_swap();

   // Call after your rendering. This is mostly to support screen/video capturing features.
   ImGuiTestEngine_PostSwap(engine);
}
```

Because the test engine has registered most hooks, its internal functions will be called by ImGui functions.
E.g. `ImGui::NewFrame()` will automatically call `ImGuiTestEngine_PostNewFrame()`. For reference this is what it does:

```cpp
// [Internal] Called automatically by NewFrame()
void ImGuiTestEngine_PostNewFrame()
{
    // [...] Various internal stuff

    // Call user GuiFunc() if active
    ImGuiTestEngine_RunGuiFunc(engine);

    // Execute one piece of TestFunc() until it yields
    engine->IO.CoroutineFuncs->RunFunc(...);

    // [...] Various internal stuff
}
```

When running the coroutine what generally happens is:
- Main thread release a mutex.
- The coroutine thread wakes up, take the mutex, resume executing TestFunc().
- After one or a few lines in the TestFunc(), an action generally requires a yield.
- The coroutine thread release the mutex.
- Main thread wakes up.
TL;DR; Main Thread and Coroutine thread ARE NEVER RUNNING IN PARALLEL.
**The use of coroutine is simply a trick to make TestFunc() easier to write code for.**

### Result export

Test results may be exported as [junit XML](https://llg.cubic.org/docs/junit/) file.
To export test results in this format, configure test engine as follows:

```cpp
ImGuiTestEngineIO& test_io = ImGuiTestEngine_GetIO(engine);
test_io.ExportResultsFile = "output_file.xml";
test_io.ExportResultsFormat = ImGuiTestEngineExportFormat_JUnitXml;
```

Results will be saved in specified output file and can be consumed by third party tools.

### Jenkins

To display test statistics in [Jenkins](https://www.jenkins.io/), follow these steps:

<details>
<summary>1. Make sure junit plugin is enabled.</summary>

![image](https://user-images.githubusercontent.com/19151258/150775561-395fa243-8bc8-4d51-bf5b-c2c5b663f254.png)

</details>

<details>
<summary>2. Enable junit result publishing in project post-build actions.</summary>

![image](https://user-images.githubusercontent.com/19151258/150775093-263d7109-3b8c-4f14-be00-8915c22d17cc.png)

</details>

<details>
<summary>3. Specify a path to XML output file.</summary>

![image](https://user-images.githubusercontent.com/19151258/150776202-e1a87f76-99b1-4e89-997f-761ba20c47e7.png)

</details>
