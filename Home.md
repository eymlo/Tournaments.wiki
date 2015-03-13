```ruby
def save(options = {})
  raise if options[:name].nil?
  raise if options[:url].nil?
  raise if options[:cities].nil?
  options[:country] ||= 'USA'
  raise if options[:ad_set_id].nil? || !options[:ad_set_id].is_a?(Integer)
  ...
end
```

```ruby
AdStruct = ApiSpecStruct.create(
  :name => { :required => true },
  :url => { :required => true },
  :cities => { :required => true },
  :country => { :default => 'USA' },
  :ad_set_id => { :required => true, :numericality => true }
)

def save(struct)
  raise struct.errors.to_s unless struct.valid?
  ...
end
```


```ruby
struct_form = {
  :name => 'Name',
  :url => 'http://flipp.com',
  :cities => [],
  :ad_set_id => 3
}.to_struct(AdStruct)

hash_form = struct_form.to_hash
```