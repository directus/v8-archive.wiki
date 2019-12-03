# Plugins

## Lodash

Lodash is globally available in the browser. It's accessible under the `_` name:

```js
{
  computed: {
    fields() {
      return _.keyBy(this.fields, "field");
    }
  }
}
```

## Directus SDK

Accessing the API is done through the Directus JavaScript SDK. The whole SDK is available in the `$api` property:

```js
{
  created() {
    this.$api.getItems("projects")
      .then(res => res.data)
      .then(fields => {
        this.fields = fields;
        this.loading = false;
      });
  }
}
```

# Working with the API

Directus 7 heavily uses the [Directus JavaScript SDK](https://github.com/directus/directus-sdk-javascript/) for it's communication with the connected API.

The SDK handles keeping the user logged in and has a wide variety of available methods.

The SDK can be used anywhere in the app or extensions by using `this.$api`.

For example:

```js
export default {
  name: "example-component",
  data() {
    return {
      loading: false,
      error: null,
      data: null
    };
  },
  created() {
    this.$api.getItems("projects")
      .then(res => res.data)
      .then(items => {
        this.loading = false;
        this.data = items;
      })
      .catch(err => {
        this.loading = false;
        this.error = err;
      });
  }
}
```

Using the API in this fashion has a couple of big advantages over requesting the API separately. The most important being the fact that you immediately have access to the logged in user. 
Authentication is fully handled by the SDK, so you don't have to worry about it.

