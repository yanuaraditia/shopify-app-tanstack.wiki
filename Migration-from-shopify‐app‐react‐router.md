If your app currently uses `@shopify/shopify-app-react-router`, use this checklist to migrate directly to `@yanuaraditia/shopify-app-tanstack`.

> [!WARNING]
> If your current project started from a **Remix template** (for example `shopify-app-template-remix`), read this official guide first before using the steps below:
> https://github.com/Shopify/shopify-app-template-react-router/wiki/Upgrading-from-Remix
>
> This guide assumes your app is already on the React Router template baseline.

## 1. Ensure your `shopify.web.toml` matches TanStack Router runtime

If your app still has Remix-oriented process config, update `shopify.web.toml`:

```diff
name = "remix"
roles = ["frontend", "backend"]
webhooks_path = "/webhooks/app/uninstalled"

[commands]
predev = "bunx prisma generate"
- dev = "bunx prisma migrate deploy && bun react-router dev"
+ dev = "bunx prisma migrate deploy && bun run dev"
```

## 2. Replace package dependencies

```diff
- bun remove @shopify/shopify-app-react-router
+ bun add @yanuaraditia/shopify-app-tanstack @tanstack/react-router
```

Or update `package.json` directly:

```diff
  "dependencies": {
-   "@shopify/shopify-app-react-router": "^x.y.z",
+   "@yanuaraditia/shopify-app-tanstack": "^1.0.0",
+   "@tanstack/react-router": "^1.x",
  }
```

If your app uses Polaris web component types, keep or add:

```sh
bun add -d @shopify/app-bridge-ui-types
```

`package.json` alternative:

```diff
  "devDependencies": {
+   "@shopify/app-bridge-ui-types": "^0.2.1"
  }
```

## 3. Update your `tsconfig.json`

This package is built for the Vite ecosystem and expects `moduleResolution: bundler`. Extend your app's `tsconfig.json` from the base config below or update your existing one to match these key options:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "jsx": "preserve",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "esModuleInterop": true,
    "skipLibCheck": true,
    "noEmit": true
  }
}
```

If your app has a `tsconfig.json` that extends `@shopify/typescript-configs/library.json`, remove that external extend and inline the options above instead. Vercel and other CI environments may not have that package available at build time.

## 4. Update server imports

In your server bootstrap (for example `app/shopify.server.ts`), replace React Router package imports with TanStack package imports.

```diff
- import "@shopify/shopify-app-react-router/adapters/node";
- import {shopifyApp, ApiVersion, AppDistribution} from "@shopify/shopify-app-react-router/server";
+ import "@yanuaraditia/shopify-app-tanstack/adapters/node";
+ import {shopifyApp, ApiVersion, AppDistribution} from "@yanuaraditia/shopify-app-tanstack/server";
```

If you use boundary headers, update those imports too:

```diff
- import {boundary} from "@shopify/shopify-app-react-router/server";
+ import {boundary} from "@yanuaraditia/shopify-app-tanstack/server";
```

## 5. Wrap protected UI routes with the new AppProvider

For embedded admin routes, use `AppProvider` from this package's React entrypoint:

```tsx
import {AppProvider} from '@yanuaraditia/shopify-app-tanstack/react';

export function AppShell({
  apiKey,
  children,
}: {
  apiKey: string;
  children: React.ReactNode;
}) {
  return (
    <AppProvider embedded apiKey={apiKey}>
      {children}
    </AppProvider>
  );
}
```

For non-embedded routes (like login), disable embedding explicitly:

```tsx
import {AppProvider} from '@yanuaraditia/shopify-app-tanstack/react';

export function PublicShell({children}: {children: React.ReactNode}) {
  return <AppProvider embedded={false}>{children}</AppProvider>;
}
```

If you want TanStack Devtools inside the same shell, pass it through `routerDevtools` (opt-in):

```tsx
import {TanStackRouterDevtools} from '@tanstack/react-router-devtools';
import {AppProvider} from '@yanuaraditia/shopify-app-tanstack/react';

export function AppShell({
  apiKey,
  children,
}: {
  apiKey: string;
  children: React.ReactNode;
}) {
  return (
    <AppProvider
      embedded
      apiKey={apiKey}
      routerDevtools={<TanStackRouterDevtools position="bottom-right" />}
    >
      {children}
    </AppProvider>
  );
}
```

You can keep it wired and disable it when needed:

```tsx
<AppProvider
  embedded
  apiKey={apiKey}
  routerDevtools={<TanStackRouterDevtools position="bottom-right" />}
  enableRouterDevtools={false}
>
  {children}
</AppProvider>
```

## 6. Move route definitions to TanStack Router

This package expects TanStack Router runtime patterns, so migrate React Router loaders/actions/components to TanStack Router route files.

At a minimum:

- Replace React Router route declarations with TanStack file-route or route-tree setup.
- Keep your existing `authenticate.admin(request)` logic in route loaders.
- Continue returning `apiKey` from protected route loaders and pass it to `AppProvider embedded apiKey={...}`.

## 7. Migrate route loaders and actions

TanStack Router does not use React Router `action` in the same way, so you should split route logic like this:

- Use `loader` for reads and initial data fetching.
- Use server endpoints (or RPC handlers) for writes/mutations that were previously in React Router `action`.
- Use TanStack Router navigation + invalidation patterns after mutations.

Example migration pattern:

```diff
+ import {createFileRoute} from '@tanstack/react-router';

- export const loader = async ({request}) => {
+ export const Route = createFileRoute('/products')({
+   loader: async ({context}) => {
+     const {request, authenticate} = context;
      await authenticate.admin(request);
      return {products: await loadProducts()};
- };
+   },
+   component: ProductsPage,
+ });

- export const action = async ({request}) => {
+ async function createProductEndpoint(request: Request) {
      await authenticate.admin(request);
      const form = await request.formData();
      await createProduct(form);
      return {ok: true};
  };
```

For each migrated route:

- Move `loader` logic into `createFileRoute(...){ loader }`.
- Move `action` logic into a server endpoint and call it from your form submit handler.
- Keep auth checks in both loader and mutation path.
- Revalidate route data after successful mutation.

## 8. Update app entry and navigation usage

- Replace React Router navigation hooks/components usage with TanStack Router equivalents (`useNavigate`, `Link`, and route APIs from `@tanstack/react-router`).
- Ensure embedded app navigation still flows through App Bridge events by rendering pages inside this package's `AppProvider`.

## 9. Validate locally

```sh
bun run build
bun run test
```

If your app fails after migration, start by checking:

- Any remaining imports from `@shopify/shopify-app-react-router`
- Missing TanStack Router route registration
- Routes that use `authenticate.admin(request)` but do not pass `apiKey` to `AppProvider`
