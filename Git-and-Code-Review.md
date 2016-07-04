# Git

**Branch Naming:** all branches (without exception) must follow the following prefixes:

`<long/mid/short/shared>-<fix/ftr/enh>-<branch description>`

* **fix:** Bug fix
* **ftr:** New feature
* **enh:** Enhancement
* **Examples:**
  *   shared-ftr-messagebus
  *   long-fix-marketmodel

If the purpose of the branch is not any of fix/ftr/enh, it is recommended to discuss with the team and update this page.

**Commits:** 
* Commit short. Commit frequently. Avoid large commits with many files or unrelated changes. 
* Give meaningful commit messages. A commit message must roughly try to answer the question "what is in this commit?" Example: "fix for issue with _some specific component_" or "new file _filename_ added for _whatever reason_" or "code refactoring for _some crazy time consuming function_".
* As a guideline, limit the length of the commit message to a maximum of 70 chars if possible. 
* If the message is long, break it into multiple lines and capture the gist of the commit in the first line.  

# Code Review

**How does it work?** All developers in the team will have to review other team members' pull requests. The  reviewer can sometimes even learn cool coding tricks from the code submitted for pull requests by a fellow developer. During review, the reviewer must keep in mind that he takes part of the responsibility if something goes wrong in the code in a pull request accepted by him.

**But my code is perfect!** Nobody's code is perfect. The code review must guarantee that the code is follows our code style and is well documented. A reviewer shall not give permission to merge a pull request if it does not follow the minimal requirements of code style and documentation. Any suggestions on code refactoring and any visible bugs that escaped unit-testing must also be reported during code review.  

The developer of a branch needs to understand that the objective of the reviewer is not to criticize his work, but to improve the quality of our code base. Any criticism needs to be taken constructively. The reviewers on the other hand must be polite in suggesting changes and pointing out mistakes.  

If you have a student or intern working with you, you will **always** review his code and you are responsible to pass these *guidelines* to him.


# Merging Process
**Before creating the pull request, the developer is responsible to **
1. Test your branch well
1. Checkout **master**
1. Pull **master**
1. Checkout the branch which needs to be pulled
1. Merge **master** into this branch
1. Resolve conflicts (if any)
1. Compile the code
1. Test the code again
1. Commit & push conflict resolutions 

After the reviewer's approval, **the developer** is responsible to:
1. Checkout master
1. Merge pull request into **master**
1. Delete the development branch right away from github.

# Code Style

**Documentation (_Mandatory_):** Code without documentation shall not be merged. You do not need to comment all fields or constructors but you need to understand when the code is not self explainable and you need to add some extra comments to help other programmers to understand your code.

Example:
```csharp
protected virtual void UploadFromMemory()
{
   // The call to GetRequestStream triggers the request executing (sends headers)
   using (Stream stream = this.request.GetRequestStream())
   {
      // Signal the upload started event; we're about to start pumping data.
      this.execDelegate.UploadStarted((UInt32)this.uploadData.Length);

      // Write data chunks in a loop; the write operations are synchronous so everytime that one completes
      // we trigger an upload progress notification
      Byte[] buffer = new Byte[WriteBufferSize];
      Int32 current = 0;

      for (; ; )
      {
        Int32 limit = this.uploadData.Length - current;
        // The amount of data we need to send is the minimum between the remaining data in the buffer
        // and the max write buffer size.
        Int32 amount = Math.Min(WriteBufferSize, limit);
        stream.Write(this.uploadData, current, amount);
        // Advance the buffer pointer and signal upload progress notification.
        current += amount;
        this.execDelegate.UploadProgressed((UInt32)current, (UInt32)this.uploadData.Length);

        // When the amount of data sent is inferior to the maximum write buffer size we've reached the
        // end of the buffer.

        if (amount < WriteBufferSize)
        {
          // All data has been pushed to the server, signal completion.
          this.execDelegate.UploadFinished((UInt32)this.uploadData.Length);
          return;
        }
      }
   }
}
```



**[Code Guidelines/Style](http://137.132.22.82:15012/simmob/index.php/coding_standards)**