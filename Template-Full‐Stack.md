## Technologies used

-  [T3 Stack](https://create.t3.gg/)
-  [Next.js](https://nextjs.org)
-  [tRPC](https://trpc.io)
-  [Prisma](https://prisma.io)
-  [Tailwind CSS](https://tailwindcss.com)
-  [NextAuth.js](https://next-auth.js.org)

## Guide to get started

## Nextjs

-  To ensure consistency among developers and projects, we adhere to a
   standardized file structure described below. All files and folders names
   should be lower case and use kebab-case. Each bullet point is a folder in
   `src`.
   -  `common`: Files used by both front-end and back-end.
   -  `interfaces`: Front-end code, describing pages, components and state.
      -  `features`: Each feature (a division of the app or page) will have a
         separate folder iside this folder containing page-specific components,
         state and styles.
   -  `server`: Back-end code, describing api endpoints, queries to the database
      and authentication services.
   -  `app`: Next.js specific code. It is in this folder where api routes and
   page paths are configured.
     <details>
       <summary>Example</summary>
       <img src="https://github.com/BeyondTheBytes/Wiki/blob/dev/media/Nextjs-File-Structure.png" width="450" style="display: block; margin-left: auto; margin-right: auto;"/>
     </details>
   <details>
     <summary>Important Tips</summary>
     <ul>
     <li>On the TRPC server, all input fields must be validated using 'zod.' It's important to ensure that an email field is a valid email, a phone number is a valid number, and so on.</li>
     <li>Adding animations with Tailwind is simple. In most cases, you just need to dynamically change styles (typically based on state variables) and add 'transition-all duration-500 ease-in-out' to ensure a smooth transition between states.</li>
     <li>Instead of many small files for every component, you can create larger files (up to 250 lines for example) with related components. Of course, avoid really large components.</li>
     <li>Keep the code as type-safe as possible. If you are doing casts or `if`s/`switch`-cases with types, there's most definetelly a better and simpler way to do it.</li>
     <li>Avoid redeclaring types. Most of the types are already defined by `Prisma` or `TRPC` itself. Use Prisma definitions if possible. If the type definition is too extensive, you can use access `TRPC` types with:</li>
     <ul>
       <li>Forms and validation should be done through `react-hook-form` and `zod`.</li>
       <<li>Avoid using ```className={`... ${...}`}```; instead, use `cn`, a utility function already available in the template. Additionally, refer to `cva` for component variations.</li>


   </ul>
     </ul>
   </details>
   <details>
       <summary>More Instructions</summary>
       <ul>
         <li>Line ending should be LF, edit `.editorconfig` or `.vscode/settings.json` if needed.</li>
         <li>Commited code should not have warnings. Setup your IDE to show errors automatically or configure commit to always run `yarn tsc --noEmit` and `yarn eslint src`.</li>
         <li>Use const with anonymous function instead of function.</li>
         <li>Use `??` intead of `||`.</li>
         <li>Prefer named parameters: `{}` instead of `param1,param2`.</li>
         <li>Keep `tailwind.config.ts` simple.</li>
       </ul>
   </details>
   <details>
       <summary>These links could be useful</summary>
       <ul>
         <li><a href="https://www.haydenbleasel.com/blog/using-clsx-tailwind-composition">https://www.haydenbleasel.com/blog/using-clsx-tailwind-composition</a></li>
       </ul>
   </details>

## Typing Naming Convention

Typings should begin with the letter "I" to indicate they are interfaces. For
example: `IUser`, `ICar`. This helps in easily identifying interfaces in the
code.

## Web Components and Pages Naming Convention

The names of components should contain a descriptive representation of their
purpose. For example:

-  A component representing a post card should be named `PostCard`.
-  A modal for displaying an image should be named `ImageModal`.

Files representing pages should follow the `Page` naming convention, for
example:

-  `HomePage`
-  `PostPage`

## Dataclasses

This is the location where global typings should be stored to be used across all
files. They are centralized to facilitate reuse.

**Location**: `src/common/dataclasses/filename.ts`

   <img src="https://github.com/BeyondTheBytes/Wiki/blob/dev/media/dataclasses.png" width="450" style="display:  block; margin-left: auto; margin-right: auto; width: 60%;"/>


## Best Practices for Front-End

### Validation

We will prioritize using Zod instead of TypeScript types or interfaces for
validating forms with React Hook Form on the front end, while utilizing tRPC on
the back end.

**Location**: ../src/common/schemas

```ts
// ../src/common/schemas/user.ts

import { z } from "../../config/zod-config";

export const loginSchema = z.object({
   email: z.string().email(),
   password: z.string().min(1)
});

export type ILogin = z.infer<typeof loginSchema>;
```

**Note:** Always import Zod using the following path to ensure consistency and
access to global Zod definitions:

```ts
import { z } from "../../config/zod-config";
```

### React Composition Pattern

The React Composition Pattern allows you to build flexible and reusable UI
components by nesting elements in a structured way. This approach makes the
component layout predictable and organized, similar to libraries like Radix UI.
Below is an example of a modal component built with TypeScript

#### Example Code:

```tsx
import React, { useState } from "react";

// Main Modal Component
const Modal: React.FC<{
   isOpen: boolean;
   onClose: () => void;
   children: React.ReactNode;
}> = ({ isOpen, onClose, children }) => {
   if (!isOpen) return null;

   return (
      <div className="modal">
         <div className="modal-overlay" onClick={onClose} />
         <div className="modal-content">
            {children}
            <button onClick={onClose}>Close</button>
         </div>
      </div>
   );
};

// Modal Layout Components
Modal.Container = ({ children }: { children: React.ReactNode }) => (
   <div className="modal-container">{children}</div>
);

Modal.Header = ({ children }: { children: React.ReactNode }) => (
   <div className="modal-header">{children}</div>
);

Modal.Title = ({ children }: { children: React.ReactNode }) => (
   <h2 className="modal-title">{children}</h2>
);

Modal.Body = ({ children }: { children: React.ReactNode }) => (
   <div className="modal-body">{children}</div>
);

Modal.Footer = ({ children }: { children: React.ReactNode }) => (
   <div className="modal-footer">{children}</div>
);

// Usage Example
const App: React.FC = () => {
   const [isOpen, setIsOpen] = useState(false);

   return (
      <div>
         <button onClick={() => setIsOpen(true)}>Open Modal</button>
         <Modal isOpen={isOpen} onClose={() => setIsOpen(false)}>
            <Modal.Container>
               <Modal.Header>
                  <Modal.Title>My Modal</Modal.Title>
               </Modal.Header>
               <Modal.Body>
                  <p>This is the modal content.</p>
               </Modal.Body>
               <Modal.Footer>
                  <button onClick={() => setIsOpen(false)}>Close</button>
               </Modal.Footer>
            </Modal.Container>
         </Modal>
      </div>
   );
};

export default App;
```

### Utilitário "cn" para Merge de Classes no Tailwind

This project includes a helper called `cn`, which makes it easy to combine Tailwind CSS classes. With this
functionality, we can unify the classes defined in a component and extend them to those passed via props.:

Example:

```ts
import { cn } from "@/interface/styles/utils";

const CardHeader = React.forwardRef<HTMLDivElement, React.HTMLAttributes<HTMLDivElement>>(
   ({ className, ...props }, ref) => (
      <div ref={ref} className={cn("flex flex-col space-y-1.5 p-6", className)} {...props} />
   )
);
```

### Using URL State with the Nuqs Library

Utilizing URL State is a good approach in some situations, avoiding the use of `useState`, such as in filters where we
can store parameters in the URL. This enhances user experience by making filters persistent and easily shareable. In the
project, the `nuqs` library is included to facilitate URL state management.

## Example of Filters with URL State Using Nuqs

Below is an example of how to implement a filter component using the Nuqs library:

```typescript
'use client';

import { useQueryState } from 'nuqs';

export function FilterExample() {
  const [searchTerm, setSearchTerm] = useQueryState('search', { defaultValue: '' });
  const [category, setCategory] = useQueryState('category', { defaultValue: 'all' });


  const items = [
    { id: 1, name: 'Apple', category: 'fruits' },
    { id: 2, name: 'Carrot', category: 'vegetables' },
    { id: 3, name: 'Banana', category: 'fruits' },
    { id: 4, name: 'Broccoli', category: 'vegetables' },
    { id: 5, name: 'Chicken', category: 'meat' },
  ];

  const filteredItems = items.filter(item => {
    const matchesSearch = item.name.toLowerCase().includes(searchTerm.toLowerCase());
    const matchesCategory = category === 'all' || item.category === category;
    return matchesSearch && matchesCategory;
  });

  return (
    <div>
      <h1>Filter Example</h1>
      <input
        type="text"
        value={searchTerm}
        placeholder="Search..."
        onChange={e => setSearchTerm(e.target.value || null)}
      />
      <select value={category} onChange={e => setCategory(e.target.value)}>
        <option value="all">All</option>
        <option value="fruits">Fruits</option>
        <option value="vegetables">Vegetables</option>
        <option value="meat">Meat</option>
      </select>
      <ul>
        {filteredItems.map(item => (
          <li key={item.id}>{item.name}</li>
        ))}
      </ul>
    </div>
  );
}
```

## Creating Prisma Typings with a Consistent Naming Convention

To maintain a standardized approach to type definitions in our project, we will create typings for the Prisma models
using a naming convention of `ITyping`. This will allow us to manage our types effectively and ensure consistency
throughout the application.

### Guidelines for Defining Prisma Typings

1. **Exporting Types:** Always export a type by renaming the original Prisma type. This will facilitate reference in
   other parts of the application.

2. **Adding Relationships:** Include any necessary relationships in the typings to ensure that the types reflect the
   actual data structure in the database.

3. **Centralized Definitions:** Create a dedicated file for these typings, such as `dataclasses.ts`, so that all type
   definitions are easily accessible and can be imported from a single location.

### Example Typing Definition

Here is an example of how to create typings for a Prisma model in `dataclasses.ts`:

```typescript
// dataclasses.ts

import { Prisma } from "@prisma/client";

// Define the IPostWithComments type including comments
export type IPostWithComments = Prisma.PostGetPayload<{
   include: {
      comments: true; // Includes related comments
   };
}>;

// Define the IUser type including posts
export type IUser = Prisma.UserGetPayload<{
   include: {
      posts: true; // Includes related posts
   };
}>;
```


## Best Practices for Back-End Structure

It is not necessary to create an individual Prisma schema for each table; it is
ideal to separate them only when needed, such as when dealing with very large or
complex schemas and flows.

Similarly, you don’t always need to create an individual method file for every
TRPC logic. If the logic is simple, you can place a function in the router.ts
file, as shown in the example below:

```ts
import { ILogin, loginSchema } from "@/common/schemas/post";
import { prisma } from "@/server/prisma";
import { createTRPCRouter, procedures } from "@/server/trpc";

const p = procedures.protected;

export const authRouter = createTRPCRouter({
   login: p.input(loginSchema).mutation(async ({ input }) => login(input))
});

const login = async (data: ILogin) => {
   return prisma.user.findUnique({
      where: {
         email: data.email
      }

      //TODO: add password check
   });
};
```

### Observation
- You should only abstract logic into separate files within methods/ or repository.ts when the logic is really complex.
- For simpler cases, you can put everything directly in router.ts to keep things more organized and simple.

Example:

```ts
// router.ts
export const postRouter = createTRPCRouter({
   findPost: p.query(async () => findPost())
});

const findPost = async () => {
   return prisma.post.findMany();
};
```


## Organization of Prisma Schemas

Prisma schemas should be located in the `prisma/schema` folder. The main file
should always be `schema.prisma`. Depending on the complexity and size of the
database, you should split the schema into separate files, such as:

-  `prisma/schema/user.prisma`
-  `prisma/schema/post.prisma`
-  `prisma/schema/comment.prisma`

   #### Notes

   -  The main file should always be `schema.prisma`.
   -  For this organizational method to work properly, the main schema must
      include the `prismaSchemaFolder` flag in the `PreviewFeatures`.

        <img src="https://github.com/BeyondTheBytes/Wiki/blob/dev/media/prisma-preview-features.png" width="450" style="display: block; margin-left: auto; margin-right: auto; width: 60%;"/>

## tRPC Structure in the Project

In this project, tRPC is used to manage communication between the client and the
server in a secure and efficient way. The route structure is organized
modularly, allowing for easy maintenance and expansion of functionalities.

## Directory Structure for routes

```bash
routes/
│  post/
│  ├── methods/
│  │   └── find-posts.ts
│  ├── repository.ts
│  └── router.ts
```

-  `post/`: Directory for the `post` route.
-  `methods/`: Directory for the `methods` of the `post` route.
-  `repository.ts`: File for the `repository` of the `post` route.
-  `router.ts`: File for the `router` of the `post` route.

## Typing with Relations using Prisma.GetPayload

Prisma’s GetPayload utility allows you to define TypeScript types that
automatically include related models when querying the database.

#### Example

For the following Prisma schema:

```prisma
  model Post {
  id        Int      @id @default(autoincrement())
  name      String
  content   String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  createdBy   User      @relation(fields: [createdById], references: [id])
  createdById String
  comments    Comment[]
}

model Comment {
  id        Int      @id @default(autoincrement())
  text      String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  post   Post    @relation(fields: [postId], references: [id])
  postId Int
  user   User?   @relation(fields: [userId], references: [id])
  userId String?
}
```

To type the query fetching a Post with comments relation:

```ts
type PostWithRelations = Prisma.PostGetPayload<{
   include: {
      comments: true;
   };
}>;
```

## Drizzle Extension

This project also uses Drizzle as an extension to Prisma. The command to
generate the Drizzle schema is the same as for Prisma:

```bash
yarn prisma generate
```

Depending on the database type, you need to adjust the type in Drizzle. To do
this, import Drizzle in the ./src/server/prisma.ts file, configuring the
appropriate database type:

```ts
import { drizzle } from "drizzle-orm/prisma/[pg, or, mysql, ...]";
```

By default the template will be defined with postgress.


### Example Usage

With Drizzle integrated into your Prisma setup, you can perform database operations seamlessly. Below are examples demonstrating how to insert a new user and retrieve a list of users using Drizzle:
```ts
import { User } from './path/to/your/models'; // Import your Prisma User model

// Insert a new user
await prisma.$drizzle.insert().into(User).values({ email: 'sorenbs@drizzle.team', name: 'Søren' });

// Retrieve all users
const users = await prisma.$drizzle.select().from(User);
console.log(users);
```

## Environment Variables

1. Variable Configuration: Ensure that your environment variables are defined
   correctly in a .env.local file at the root of your project. Next.js
   automatically loads these variables at runtime.

```plaintext
# .env
NEXT_PUBLIC_API_URL=https://api.example.com
NEXT_PUBLIC_ANOTHER_VARIABLE=value
```

2. Accessing Variables: To access these variables in your code, use process.env.
   In your .src/config/env.js file, you can centralize access to the variables.

```js
import { z } from "zod";
import { createEnv } from "@t3-oss/env-nextjs";

export const env = createEnv({
   server: {
      DATABASE_URL: z.string().url(),
      NODE_ENV: z
         .enum(["development", "test", "production"])
         .default("development"),
      JWT_SECRET: z.string()
   },
   client: {}, // Add your client-side variables here.
   runtimeEnv: {
      DATABASE_URL: process.env.DATABASE_URL,
      NODE_ENV: process.env.NODE_ENV,
      JWT_SECRET: process.env.JWT_SECRET
   },
   skipValidation: !!process.env.SKIP_ENV_VALIDATION,
   emptyStringAsUndefined: true
});
```

3. Importing Variables: In other parts of your project, you can import the
   environment variables as needed.

```ts
import { env } from "./config/env";

console.log(env.DATABASE_URL);
```

## CI/CD & Deployment

This project comes with pre-configured Continuous Integration (CI) and Continuous Deployment (CD) using GitHub Actions.

- **Automatic Deploy:**
  - Every commit/push to the main branches (`develop` and `main`) triggers the corresponding deploy workflow.
  - Deployments are handled automatically on Vercel, as defined in the project's `.github/workflows` files.
  - **All environment variables must be configured as GitHub repository secrets.** You do NOT need to set environment variables in Vercel, since the build and deploy are performed entirely within GitHub Actions.

### How to configure CI/CD in your repository

1. **Fork or clone this repository as usual.**
2. **On GitHub:**
   - Go to `Settings` → `Secrets and variables` → `Actions`.
   - Add all environment variables from your `.env` file as repository secrets.
   - See the official guide: [Creating encrypted secrets for a repository](https://docs.github.com/en/actions/security-guides/encrypted-secrets#creating-encrypted-secrets-for-a-repository)
3. **Vercel Tokens:**
   - Generate and add your Vercel access tokens as secrets in GitHub, following the structure in the project's workflow YAML files.

### Deploy Flow

- **Development:**
  - Push to the `develop` branch → automatic deploy to the development/staging environment.
- **Production:**
  - Push to the `main` branch → automatic deploy to the production environment.

You can monitor deploy status in the GitHub "Actions" tab and in the Vercel dashboard.



## Authentication & Security

### How login works

**OAuth Flow:**

1. User clicks "Login with Google" → redirects to `/api/auth/signin/google`
2. System generates CSRF-protected state and redirects to Google OAuth
3. User authorizes on Google → Google redirects back with code + state
4. System validates CSRF state, exchanges code for user data
5. Creates session with IP tracking and secure cookies
6. User is logged in with refresh token rotation

**Magic Link Flow:**

1. User enters email → system sends magic link via SMTP
2. User clicks link → validates token and creates session
3. Automatic login with same security features

### Permission System

**User Roles & Permissions:**

- **MEMBER:** READ, CREATE
- **MANAGER:** READ, CREATE, UPDATE, SOFT_DELETE
- **ADMIN:** READ, CREATE, UPDATE, SOFT_DELETE, HARD_DELETE, SOFT_DELETE_ALL

**Route Access Control:**

Every page requires explicit permission configuration in `src/config/route-control.ts`. If a route is not defined, it
will be **inaccessible** to all users.

**Adding a new page with permissions:**

1. Create your page/component
2. Define route permissions in `src/config/route-control.ts`:

```typescript
export const routesPermissions = [
   {
      path: "/",
      rolesAllowed: [UserRole.MEMBER, UserRole.MANAGER, UserRole.ADMIN]
   },
   {
      path: "/admin-dashboard",
      rolesAllowed: [UserRole.ADMIN]
   },
   {
      path: "/manager-reports",
      rolesAllowed: [UserRole.MANAGER, UserRole.ADMIN]
   },
   // Your new page
   {
      path: "/new-feature",
      rolesAllowed: [UserRole.MEMBER, UserRole.MANAGER, UserRole.ADMIN]
   }
];
```

⚠️ **Important:** Routes not defined in `routesPermissions` will be blocked by the middleware and redirect to
`/unauthorized`.

**Permission checking in components:**

```typescript
import { checkPermission, Permissions } from "@/common/permissions";
import { UserRole } from "@prisma/client";

// Check if user can delete items
const canDelete = checkPermission(user.role, [Permissions.SOFT_DELETE]);

// Conditional rendering based on permissions
{canDelete && <DeleteButton />}
```

### Adding a new OAuth provider

**Example: Discord OAuth**

1. Create `src/lib/auth/providers/discord.ts`:

```typescript
import { generateCSRFState } from "../csrf-protection";
import type { AuthProvider } from "../types";

export const discordProvider: AuthProvider = {
   name: "discord",
   type: "oauth",
   async getAuthUrl(redirectUrl?: string) {
      // Implementation here
   },
   async handleCallback(code: string) {
      // Implementation here
   }
};
```

2. Register in `src/lib/auth/manager.ts`:

```typescript
import { discordProvider } from "./providers/discord";

registerProvider(discordProvider);
```

3. Add to `.env`:

```bash
DISCORD_CLIENT_ID="your-id"
DISCORD_CLIENT_SECRET="your-secret"
```

4. Use in frontend:

```tsx
<button onClick={() => (window.location.href = "/api/auth/signin/discord")}>Login with Discord</button>
```

### Security features

- **CSRF Protection:** HMAC-SHA256 signed tokens with timing-safe validation
- **Rate Limiting:** Per-endpoint, per-IP limits to prevent brute-force attacks
- **Security Headers:** Comprehensive CSP, HSTS, X-Frame-Options, and more
- **Session Security:** Short-lived access tokens with automatic refresh token rotation
- **IP Tracking:** Session anomaly detection and security monitoring
- **Route Protection:** Middleware-level access control with role-based permissions

---

