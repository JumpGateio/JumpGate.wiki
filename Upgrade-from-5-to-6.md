# Changes

## Websockets

We use reverb now for handling sockets.  To get this running, make sure you run `php artisan reverb:start --debug` on your local env.  If you want details in pulse as well, run `php artisan pulse:check` in another terminal.

## Vue

### Components

When defining the base pieces of your vue component, there are some changes that were made.

#### Script section setup

A few things need to change.

1. Use `<script setup>` to start your javascript section.
2. When importing other vue components, add the `.vue` at the end.  Previously this could be left off, but that is no longer the case.
2. To use inertia persistent layouts, just set `defineOptions({layout: Layout})` to the vue file.  We used the full render version previously, but the shorthand works fine now.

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
<script setup>
import Layout from "@/Shared/Layout.vue"

const name = 'Home-Index';

defineOptions({layout: Layout})

const props = defineProps({
  loggedIn: Boolean,
});
</script>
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

** New Version**

```javascript
    import {useForm} from "@inertiajs/vue3";

    const form = useForm({
      email:    null,
      password: null,
    })

    function submit()
      {
        form.post(route('auth.login'))
      }
    }
```

### Broadcasting

Server-side, this still works the same.  Client-side it gets somewhat odd.

```javascript
onMounted(() => {
  Echo.channel(`testing`)
    .listen('TestBroadcasting', (e) => {
      console.log('got event');
      console.log(e);
    });
});
```

You still use echo like you always have otherwise.  The echo config is pulled in with the `app.ts` file pulling in `echo.js`.