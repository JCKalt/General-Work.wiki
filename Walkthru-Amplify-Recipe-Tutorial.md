# Walk thru of Amplify Recipe Tutorial
This is a walk through of the Amplify Recipe Tutorial covered here: https://www.youtube.com/watch?v=RCww-vggfr4

# Background
This is a unique tutorial. Ran into a very strange problem where the Amplify Studio data was pulling from some other place that made no sense.

I had the recipe model setup with 2 records exactly as in the demo video but the data coming into the Configured component was completely different than that.  It was some data looking like a set of technical jobs positions.

I also discovered that creating the dataset would not allow the ingredients string or steps string to be entered as markdown. Found out that switching Content endpoint suffix from data-management to content fixed this problem.

Here was the github report / discussion: https://github.com/aws-amplify/amplify-studio/issues/815

The steps here represent starting fresh again after deleting the application.

# Steps
- Created Recipe model
- Save and Deploy
- Content - change URL from /data-management to /content    (only way to get markdown option)