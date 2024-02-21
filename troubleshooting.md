## denied: installation not allowed to Create organization package

GitHub Actions is lacking permissions to create Packages. Enable this by

1. Navigate to `Settings > Actions > General`
2. Scroll to "Workflow permissions"
3. Select "Read and write permissions"

![image](https://github.com/lbianchi-lbl/notebooks-ci/assets/48035537/95ae7984-294a-4de7-8c05-23bedfe95b23)

## TypeError: 'NoneType' object is not callable in Binder log

```
Exception ignored in: <function Application.__del__ at 0x7ff33ae95090>
Traceback (most recent call last):
  File "/usr/lib/python3.10/site-packages/traitlets/config/application.py", line 1065, in __del__
  File "/usr/lib/python3.10/site-packages/traitlets/config/application.py", line 1054, in close_handlers
  File "/usr/lib/python3.10/site-packages/traitlets/traitlets.py", line 687, in __get__
  File "/usr/lib/python3.10/site-packages/traitlets/traitlets.py", line 666, in get
TypeError: 'NoneType' object is not callable
```

This is a known upstream issue coming from the Binder infrastructure (FIXME add link). It seems to have no impact other than the above error message being displayed, so it can be safely ignored.
