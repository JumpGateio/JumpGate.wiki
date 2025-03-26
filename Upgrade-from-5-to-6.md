# Changes

## Vue

### Components

When defining the base pieces of your vue component, there are some changes that were made.

#### Script section setup

A few things need to change.

1. Wrap everything in the export default in `defineComponent()`.  You will also have to pull this in from Vue.
2. Set the lang attribute to `ts`.  This is needed to properly import files and properly use the code below.
3. When importing other vue components, add the `.vue` at the end.  Previously this could be left off, but that is no longer the case.
4. To use inertia persistent layouts, just set `layout: ` to the vue file.  We used the full render version previously, but the shorthand works fine now.

**Old Version**

```vue
<script>
  export default {
    name:     'Home-Index',
    metaInfo: {title: 'Home'},

    props: {
      loggedIn: Boolean,
    },

    data()
    {
      return {
        //
      }
    },

    methods: {
      //
    }
  }
</script>
```

** New Version**

```vue
<script lang="ts">
import {defineComponent} from "vue"
import Layout from "@/Shared/Layout.vue"

export default defineComponent({
  name: 'Home-Index',

  layout: Layout,

  props: {
    loggedIn: Boolean,
  },

  data() {
    return {
      //
    }
  },

  methods: {
    //
  }
})
</script>
```

#### Forms

Inertia has changed the way it does forms.  Not major changes, but still good to know before hand.

**Old Version**

```javascript
    data()
    {
      return {
        form: useForm({
          email:    null,
          password: null,
        })
      }
    },

    methods: {
      submit()
      {
        this.form.post(this.route('auth.login'))
      }
    }
```

** New Version: data**

```javascript
    import {useForm} from "@inertiajs/vue3";

    data()
    {
      return {
        form: useForm({
          email:    null,
          password: null,
        })
      }
    },

    methods: {
      submit()
      {
        form.post(route('auth.login'))
      }
    }
```