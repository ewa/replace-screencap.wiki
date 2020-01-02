# Replace-Screencap Project Wiki Main Page

For a basic introduction, see [the GitHub Pages site](https://ewa.github.io/replace-screencap/).

This should probably be renamed to "Replace-Screenshot" as that term has become [significantly more common](https://books.google.com/ngrams/graph?content=screenshot%2Cscreen+capture&case_insensitive=on&year_start=1980&year_end=2008&corpus=15&smoothing=3&share=&direct_url=t4%3B%2Cscreenshot%3B%2Cc0%3B%2Cs0%3B%3Bscreenshot%3B%2Cc0%3B%3BScreenshot%3B%2Cc0%3B.t4%3B%2Cscreen%20capture%3B%2Cc0%3B%2Cs0%3B%3Bscreen%20capture%3B%2Cc0%3B%3BScreen%20Capture%3B%2Cc0%3B%3BScreen%20capture%3B%2Cc0%3B%3BSCREEN%20CAPTURE%3B%2Cc0#t4%3B%2Cscreenshot%3B%2Cc0%3B%2Cs0%3B%3Bscreenshot%3B%2Cc0%3B%3BScreenshot%3B%2Cc0%3B.t4%3B%2Cscreen%20capture%3B%2Cc0%3B%2Cs0%3B%3Bscreen%20capture%3B%2Cc0%3B%3BScreen%20Capture%3B%2Cc0%3B%3BScreen%20capture%3B%2Cc0%3B%3BSCREEN%20CAPTURE%3B%2Cc0) than screencap or screen capture: 

# Information & Observations (please contribute!)

## Advantages of screencap sharing
We can't hope to replace it without matching (or at least understanding) what's good about it
1. It's easy to capture: You can take a screenshot by pressing physical buttons on the phone, no navigating touch-screen menus required.
   1. This process is consistent across applications.
   2. The user doesn't have to do anything besides press the screenshot button(s) _at the moment_ the content to be shared comes up: Captured files are saved in a predictable location and can be uploaded later. 
2. Capturing is application-independent:
   1. Applications don't have to implement capturing themselves
   2. AFAIK, applications can't prevent capturing, even if they want to.
   3. You get *exactly* the same kind of capture file regardless of what application is being snapshotted.
3. Supports both intra-network/app sharing and inter-network sharing
   1. Intra-network (e.g. I capture a post in Facebook and then upload it in my own post on Facebook) is less convenient and functional than using built-in sharing options, *but* it bypasses restrictions built into the app. A Facebook user can attach an image in almost any context, many of which don't provide support for content-sharing.  And a user can share any content they can see to any context they can write to, regardless of sharing-specific permissions.
   2. It is nearly the /only/ way to do inter-network sharing:  Facebook, Twitter, Instagram, Snapchat, etc. don't tend to have native mechanisms for exporting (or linking) content from one network to another.
   3. Similarly from non-social-networking apps into a sharing network: My weather app doesn't have a specific export functionality, to /any/ format, but especially not to Twitter or Snapchat or ...  Similarly, social network tools don't provide an upload-and-insert function for file types other than images, and don't provide any functionality to capture / pull information from the source application.   
4. Inserting a capture is easy:
   1. Image upload / insertion / attachment is already a widely-implemented feature.
   2. Users are already familiar with how to add images in their preferred tools / platforms.
   3. This process ^^^^^ is fairly consistent across apps.
5. Formatting is preserved:  The image consistently captures what the user saw at the moment they took it.  There's no guarantee that it will be displayed correctly later, especially if it's scaled, but it should be reasonable.

## Limitations of screencap-based sharing

Here are some of the issues I see:
1.  By converting to an image, all information beyond "this pixel has this color (and brightness)" is lost.  This is probably more of a root cause than a specific issue.
2.  Text is "lost" - The image can still be read by a human, and conceivably an OCR tool, but the machine-readable semantics are gone.  That means no screen-reader support unless a person retypes the content as an associated caption. It also means no text-searching and no copy-and-paste of text within the image (and probably a bunch of other things I can't think of at the moment.)
3.  Functionality is lost.  Largely, this seems unavoidable and possibly even desirable: I don't want sharing a snapshot of an application's display to reproduce the application itself.  But I think there is at least one thing we do want:
   1. Working hyperlinks in text:  A screenshot of a post that originally included hyperlinks is incredibly frustrating:  It _looks_ like you should be able to follow the links, and you want to follow one of the links, but that information is just gone.