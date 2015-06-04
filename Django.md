Get query for QuerySet
----------------------
```python
str(qs.query)
```

Annotate objects in QuerySet with distinct counts of related objects
----------------------
```python
packages = Package.objects.annotate(bid_count=Count('items__bids', distinct = True))
```
Source: http://stackoverflow.com/questions/4048014/how-to-add-an-annotation-on-distinct-items