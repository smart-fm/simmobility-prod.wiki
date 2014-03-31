# Git

**Branch Naming:** all branches (without exceptions) should follow the following prefixes:

`<long/mid/short/shared>-<fix_ftr_enh>-<branch description>`

* **fix:** Bug fix
* **ftr:** New feature
* **enh:** Enhancement
* **Examples:**
  *   shared-ftr-message-bus
  *   long-fix-market-model

**Commits:** All commits shall be short and with short commit messages as well. Some rules:
* Avoid large commits.
* Commit message **shall** have a maximum of 70 chars. 
* Avoid punctuation
* Verbs in present (**Add** file X or **Fix** bug X).


# Code Review

**How does it work?** It will be guarantee that all people will do code review. All members of the team shall learn something about this process but keep in mind that the reviewer has part of the responsibility about an accepted Pull Request. But to start with this process all code should be accepted for me, Harish or Max.

**But my code is perfect!** Nobody has perfect code, the first thing that we need to guarantee is that the code is following the code style and is well documented. We are all learners on this process but keep in mind, as a reviewer you shall not give permission to merge a pull request if it does not follow the minimal requirements of code style and documentation. As reviewer you are also responsible for the branch.

If you have a student working with you will **always** review his/her code and you are responsible to pass these *guidelines* to him/her.


# Merging Process

After the reviewer approval, **the developer** is responsible for:

1. Checkout **master**
1. Pull **master**
1. Checkout **shared_ftr_mbus**
1. Merge **master** into **shared_ftr_mbus**
1. Resolve conflicts (if any)
1. Compile the code
1. Test the code again
1. Commit&Push conflicts resolution
1. Checkout master
1. Merge **shared_ftr_mbus** into **master**
1. Delete **shared_ftr_mbus**


# Code Style

**Documentation (_Mandatory_):** Code without documentation shall not me merged. You do not need to comment all fields or constructors but you need to understand when the code is not self explainable and you need to add some extra comments to help other programmers to understand your code.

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