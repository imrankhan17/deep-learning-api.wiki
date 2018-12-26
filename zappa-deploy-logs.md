```
(env) ➜  deep-learning-api git:(master) ✗ zappa deploy api
(pip 18.0 (/Library/Frameworks/Python.framework/Versions/3.6/lib/python3.6/site-packages), Requirement.parse('pip<=10.1.0,>=9.0.1'), {'zappa'})
Calling deploy for stage api..
Downloading and installing dependencies..
 - tensorflow==1.10.1: Using locally cached manylinux wheel
 - scipy==1.1.0: Using locally cached manylinux wheel
 - numpy==1.14.1: Using locally cached manylinux wheel
 - h5py==2.8.0: Using locally cached manylinux wheel
 - sqlite==python36: Using precompiled lambda package
Packaging project as gzipped tarball.
Downloading and installing dependencies..
 - sqlite==python36: Using precompiled lambda package
Packaging project as zip.
Uploading deep-learning-api-1545849964.tar.gz (104.0MiB)..
100%|████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 109M/109M [18:57<00:00, 85.2KB/s]
Uploading handler_deep-learning-api-1545850052.zip (2.6MiB)..
100%|██████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 2.74M/2.74M [00:24<00:00, 78.8KB/s]
Scheduling..
Unscheduled deep-learning-api-zappa-keep-warm-handler.keep_warm_callback.
Scheduled deep-learning-api-zappa-keep-warm-handler.keep_warm_callback with expression rate(4 minutes)!
Uploading deep-learning-api-template-1545851224.json (1.6KiB)..
100%|██████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 1.63K/1.63K [00:00<00:00, 17.7KB/s]
Oh no! An error occurred! :(

==============

Traceback (most recent call last):
  File "/Library/Frameworks/Python.framework/Versions/3.6/lib/python3.6/site-packages/zappa/cli.py", line 2693, in handle
    sys.exit(cli.handle())
  File "/Library/Frameworks/Python.framework/Versions/3.6/lib/python3.6/site-packages/zappa/cli.py", line 504, in handle
    self.dispatch_command(self.command, stage)
  File "/Library/Frameworks/Python.framework/Versions/3.6/lib/python3.6/site-packages/zappa/cli.py", line 541, in dispatch_command
    self.deploy(self.vargs['zip'])
  File "/Library/Frameworks/Python.framework/Versions/3.6/lib/python3.6/site-packages/zappa/cli.py", line 801, in deploy
    self.zappa.add_binary_support(api_id=api_id, cors=self.cors)
  File "/Library/Frameworks/Python.framework/Versions/3.6/lib/python3.6/site-packages/zappa/core.py", line 1540, in add_binary_support
    restApiId=api_id
  File "/Library/Frameworks/Python.framework/Versions/3.6/lib/python3.6/site-packages/botocore/client.py", line 357, in _api_call
    return self._make_api_call(operation_name, kwargs)
  File "/Library/Frameworks/Python.framework/Versions/3.6/lib/python3.6/site-packages/botocore/client.py", line 661, in _make_api_call
    raise error_class(parsed_response, operation_name)
botocore.errorfactory.NotFoundException: An error occurred (NotFoundException) when calling the GetRestApi operation: Invalid REST API identifier specified 948299553699:v3ozaad300

==============

Need help? Found a bug? Let us know! :D
File bug reports on GitHub here: https://github.com/Miserlou/Zappa
And join our Slack channel here: https://slack.zappa.io
Love!,
 ~ Team Zappa!
```