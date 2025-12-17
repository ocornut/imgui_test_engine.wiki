(Note: For users running tests interactively in GUI mode, the Test Engine UI (`ImGuiTestEngine_ShowTestEngineWindows()` function) allows you to browse, filter, run tests, inspect their log and tweaks options.)

Test results may be printed to TTY using the `ImGuiTestEngine_PrintResultSummary()` function.

Test results may be exported as [junit XML](https://llg.cubic.org/docs/junit/) file.
To export test results in this format, configure test engine as follows:

```cpp
ImGuiTestEngineIO& test_io = ImGuiTestEngine_GetIO(engine);
test_io.ExportResultsFilename = "output_file.xml";
test_io.ExportResultsFormat = ImGuiTestEngineExportFormat_JUnitXml;
```

Results will be saved in specified output file and can be consumed by third party tools.

As a reference, the [imgui_test_suite](https://github.com/ocornut/imgui_test_engine/blob/main/imgui_test_suite/imgui_test_suite.cpp) application (for testing Dear ImGui itself) uses `-export-file` and `-export-format` parameters to specify those on the command-line. You may want to adopt a similar approach in your application.

You may also call `ImGuiTestEngine_ExportEx()` in your code. Note however that registration in `ImGuiTestEngineIO` ensure that export is done if the application crashes.

### Exporting on Crash

If your application has an existing crash handler, call `ImGuiTestEngine_CrashHandler()` from it to ensure results are exported if the application crashes. For result to be exported you need to fill `test_io.ExportResultsFormat` and `test_io.ExportResultsFilename` fields.

If your application doesn't have an existing crash handler, you may call `ImGuiTestEngine_InstallDefaultCrashHandler()` to register one which will call `ImGuiTestEngine_CrashHandler()`. 

### Using JUnit with Jenkins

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