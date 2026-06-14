# Research Envoding Handling

I need to understand how MediaExplorer currently handles HTTP response encoding. Search the codebase for:

1. How HTML responses are fetched and decoded (look for HttpClient, ReadAsStringAsync, Encoding in MainPage.xaml.cs, JavaScriptEngine.cs, CustomHtmlEngine.cs, BrowserApi.cs)
2. Whether there's any charset detection logic (look for "charset", "encoding", "windows-1251", "iso-8859", "Content-Type" across all .cs files)
3. How the HTML is passed to the parser (look for the flow from HTTP response → string → NiL.JS eval or HTML parser)

Report:
- Exact file paths and line numbers where encoding is handled
- Current approach (is it always UTF-8?)
- Where charset detection should be added
- Any existing encoding-related code
Let me read the key encoding-related sections in detail.

Now let me look at the main page load flow and ResourceManager.cs:

Now let me read the full ResourceManager.cs FetchTextAsync method:

Let me also check the JavaScriptEngine fetch/XHR path and the CustomHtmlEngine's interaction with encoding:

Let me now look at the fetch API response handling and the CustomHtmlEngine render pipeline:

