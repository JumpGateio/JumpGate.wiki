# Changes

## Vue

### Components

When defining the base pieces of your vue component, there are some changes that were made.

#### Script section setup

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