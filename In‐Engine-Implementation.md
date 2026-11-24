> [!IMPORTANT] 
> These implementations are only for the backend logic. 
  You will need to build your own frontend and bug-report UI/UI logic. 

### C# Implementation
```C#
using System;
using System.Collections;
using System.IO;
using System.Text;
using UnityEngine;
using UnityEngine.Networking;

public class Reporter : MonoBehaviour
{
    public enum Severity { LOW, MEDIUM, HIGH, CRITICAL }

    [Serializable]
    private class Report
    {
        public string title;
        public string message;
        public string severity;
    }
    
    private const int ImageQuality = 80;
    private const int MaxLogBytes = 64 * 1024;

    [Header("HTTP Settings")]
    [SerializeField] private string reportUrl = "https://<your-render-domain>.onrender.com/api/report";
    [SerializeField] private int requestTimeout = 60;

    private Texture2D _screenshot;

    // Only call this before the menu is open when opening the bug report menu
    public void CaptureScreenshot(Action onCaptured = null)
    {
        StartCoroutine(CaptureRoutine(onCaptured));
    }

    private IEnumerator CaptureRoutine(Action onCaptured)
    {
        yield return new WaitForEndOfFrame();

        if (_screenshot != null) Destroy(_screenshot);
        _screenshot = ScreenCapture.CaptureScreenshotAsTexture();

        onCaptured?.Invoke();
    }

    /// This is the send button on click logic, 
    // make sure to hook it up to your send report button.
    /// Replace the placeholder values with UI input fields.
    public void OnSendButtonPressed()
    {
        SendReport("User input title here", "User input message here", Severity.MEDIUM);
    }

    /// Constructs the report into a JSON/Multipart format.
    public void SendReport(string title, string message, Severity severity)
    {
        var report = new Report
        {
            title = title,
            message = message,
            severity = severity.ToString()
        };

       // This handles packing the screenshot, not taking it.
       // That logic needs to be hooked up. 
        byte[] screenshot = _screenshot != null
            ? _screenshot.EncodeToJPG(ImageQuality)
            : Array.Empty<byte>();

        string logText = ReadLogTail();

        StartCoroutine(Send(report, screenshot, logText));
    }

    /// Unity logs are big, so this only reads the last 64 kilobytes of it. 
    private static string ReadLogTail()
    {
        string path = Application.consoleLogPath;
        if (string.IsNullOrEmpty(path) || !File.Exists(path)) return string.Empty;

        try
        {
            using (var filestream = new FileStream(path, FileMode.Open, FileAccess.Read, FileShare.ReadWrite))
            {
                long start = Math.Max(0, filestream.Length - MaxLogBytes);
                filestream.Seek(start, SeekOrigin.Begin);

                var buffer = new byte[filestream.Length - start];
                int read = 0;
                while (read < buffer.Length)
                {
                    int fileIterator = filestream.Read(buffer, read, buffer.Length - read);
                    if (fileIterator == 0) break;
                    read += fileIterator;
                }
                return Encoding.UTF8.GetString(buffer, 0, read);
            }
        }
        catch (Exception e)
        {
            Debug.LogWarning($"Couldn't read log file: {e.Message}");
            return string.Empty;
        }
    }

    /// Sends an HTTP POST request to the API. 
    private IEnumerator Send(Report report, byte[] screenshot, string logText)
    {
        string json = JsonUtility.ToJson(report);
        byte[] body;
        string contentType;

        // If we don't have a screenshot or log attachment,
        // just send the request as a JSON request and not Multipart. 
        if (screenshot.Length == 0 && string.IsNullOrEmpty(logText))
        {
            body = Encoding.UTF8.GetBytes(json);
            contentType = "application/json";
        }
        else
        {
            string boundary = "BugBoundary" + Guid.NewGuid().ToString("N");
            using (var ms = new MemoryStream())
            {
                WritePart(ms, boundary, "name=\"report\"", "application/json",
                    Encoding.UTF8.GetBytes(json));

                if (screenshot.Length > 0)
                    WritePart(ms, boundary, "name=\"screenshot\"; filename=\"screenshot.jpg\"",
                        "image/jpeg", screenshot);

                if (!string.IsNullOrEmpty(logText))
                    WritePart(ms, boundary, "name=\"log\"; filename=\"log.txt\"",
                        "text/plain", Encoding.UTF8.GetBytes(logText));

                WriteString(ms, $"--{boundary}--\r\n");
                body = ms.ToArray();
            }
            contentType = "multipart/form-data; boundary=" + boundary;
        }

        using (var request = new UnityWebRequest(reportUrl, UnityWebRequest.kHttpVerbPOST))
        {
            request.uploadHandler = new UploadHandlerRaw(body) { contentType = contentType };
            request.downloadHandler = new DownloadHandlerBuffer();
            request.SetRequestHeader("Content-Type", contentType);
            request.timeout = requestTimeout;

            Debug.Log("Sending report...");
            yield return request.SendWebRequest();

            if (request.result == UnityWebRequest.Result.Success)
            {
                Debug.Log("Report sent.");
            }
            else
            {
                Debug.LogWarning($"Couldn't send the report ({request.error}). " +
                                 "Check your internet connection and try again.");
            }
        }
    }

    private static void WritePart(Stream stream, string boundary, string disposition,
        string contentType, byte[] data)
    {
        WriteString(stream,
            $"--{boundary}\r\n" +
            $"Content-Disposition: form-data; {disposition}\r\n" +
            $"Content-Type: {contentType}\r\n\r\n");
        stream.Write(data, 0, data.Length);
        WriteString(stream, "\r\n");
    }

    private static void WriteString(Stream stream, string s)
    {
        byte[] bytes = Encoding.UTF8.GetBytes(s);
        stream.Write(bytes, 0, bytes.Length);
    }
}
```
### GDScript Implementation
```GDScript

const IMAGE_QUALITY: float = 0.8
const MAX_LOG_BYTES: int = 64 * 1024

@export_category("HTTP Settings")
@export var report_url := "https://<your-render-domain>.onrender.com/api/report"
@export var request_timeout: float = 60.0

@onready var _http := HTTPRequest.new()
var _screenshot: Image

func _ready() -> void:
	_http.timeout = request_timeout

## This is the logic called when the report is submitted.
## This function constructs the data into a format that the API can recieve.
func _on_send_button_pressed() -> void:
	var report := {
		"title": "User input title here",
		"message": "User input message here",
		"severity": "User input severity here. (Must match LOW, MEDIUM, HIGH, CRITICAL)",
	}

        # This only packs and sends the screenshot, the logic for taking a screenshot should happen
        # when the menu is opened.
	var screenshot := PackedByteArray()
	screenshot = _screenshot.save_jpg_to_buffer(IMAGE_QUALITY)

	var log_text := FileAccess.get_file_as_string("user://logs/godot.log").right(MAX_LOG_BYTES)

	_send(report, screenshot, log_text)

## This sends the actual HTTP request.
func _send(report: Dictionary, screenshot: PackedByteArray, log_text: String) -> void:
	var err: Error
	if screenshot.is_empty() and log_text.is_empty():
		err = _http.request(report_url, ["Content-Type: application/json"],
				HTTPClient.METHOD_POST, JSON.stringify(report))
	else:
		var boundary := "BugBoundary"
		var body := _part(boundary, 'name="report"', "application/json",
				JSON.stringify(report).to_utf8_buffer())
		if not screenshot.is_empty():
			body += _part(boundary, 'name="screenshot"; filename="screenshot.jpg"',
					"image/jpeg", screenshot)
		if not log_text.is_empty():
			body += _part(boundary, 'name="log"; filename="log.txt"',
					"text/plain", log_text.to_utf8_buffer())
		body += ("--%s--\r\n" % boundary).to_utf8_buffer()
		err = _http.request_raw(report_url,
				["Content-Type: multipart/form-data; boundary=" + boundary],
				HTTPClient.METHOD_POST, body)

	if err == OK:
        print("Sending report...")
	else:
		print("Couldn't send the report. Check your internet connection and try again.")
	
	
## Call this before opening the menu.	
func _take_screenshot() -> void:	
    _screenshot = get_viewport().get_texture().get_image()
```