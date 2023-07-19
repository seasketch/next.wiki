# July 19, 2023

Spatial uploads now use GraphQL subscriptions to get updates on the progress of data processing, and handling of updates has been split into two separate graphile-worker tasks. For the end-user, this means:

  * The system is more robust, handling multiple open tabs better and it is not vulnerable to failure during server updates or crashes
  * It's faster and more responsive, showing progress bars more accurately. Small uploads should be processed noticeably faster.

# July 17, 2023

The spatial data upload handling system has been improved to address some long-standing annoyances.

  * Uploads can now include spaces, parenthesis, and other special characters
  * Zipped-shapefiles than include unrecognized extra files should no longer trigger errors
  * Uploaded point geometry will now correctly show a default style, including a label if a suitable property is detected

<img style="border:1px solid black;" width="1231" alt="Screenshot 2023-07-17 at 10 38 40 AM" src="https://github.com/seasketch/next/assets/511063/0a69bc2f-96e8-4643-b972-f42141159c80">
