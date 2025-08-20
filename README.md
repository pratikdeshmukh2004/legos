# 🎨 React Component Library

A modern React component library built with TypeScript, TailwindCSS, and Storybook. This project showcases two reusable UI components: **InputField** and **DataTable**.

## 🚀 Features

### InputField Component
- ✅ Multiple variants: outlined, filled, ghost
- ✅ Three sizes: small, medium, large
- ✅ Validation states with error messages
- ✅ Password field with show/hide toggle
- ✅ Clear button functionality
- ✅ Loading states
- ✅ Disabled states
- ✅ Accessibility features (ARIA labels, keyboard navigation)
- ✅ TypeScript support with full type safety

### DataTable Component
- ✅ Sortable columns
- ✅ Row selection (single/multiple)
- ✅ Pagination support
- ✅ Loading and empty states
- ✅ Custom cell rendering
- ✅ Responsive design
- ✅ Striped and hover effects
- ✅ Compact mode
- ✅ TypeScript generics for type-safe data

## 🛠️ Tech Stack

- **React 19** - Latest React with modern features
- **TypeScript** - Full type safety and better developer experience
- **TailwindCSS 4** - Utility-first CSS framework
- **Storybook** - Component documentation and development
- **Vite** - Fast build tool and development server

## 📦 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd legos
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Start Storybook**
   ```bash
   npm run storybook
   ```

## 🎯 Usage

### InputField

```tsx
import InputField from './components/InputField';

// Basic usage
<InputField
  label="Username"
  placeholder="Enter your username"
  value={username}
  onChange={(e) => setUsername(e.target.value)}
/>

// Advanced usage with validation
<InputField
  label="Email"
  type="email"
  placeholder="john@example.com"
  value={email}
  onChange={(e) => setEmail(e.target.value)}
  required
  showClearButton
  variant="outlined"
  size="md"
  errorMessage={emailError}
  invalid={!!emailError}
  helperText="We'll never share your email"
/>

// Password with toggle
<InputField
  label="Password"
  type="password"
  showPasswordToggle
  showClearButton
  required
  value={password}
  onChange={(e) => setPassword(e.target.value)}
/>
```

### DataTable

```tsx
import DataTable from './components/DataTable';
import type { Column } from './components/DataTable/DataTable.types';

interface User {
  id: number;
  name: string;
  email: string;
  role: string;
}

const columns: Column<User>[] = [
  { key: 'name', title: 'Name', dataIndex: 'name', sortable: true },
  { key: 'email', title: 'Email', dataIndex: 'email', sortable: true },
  {
    key: 'role',
    title: 'Role',
    dataIndex: 'role',
    render: (value) => (
      <span className={`px-2 py-1 rounded text-xs ${
        value === 'Admin' ? 'bg-purple-100 text-purple-800' : 'bg-gray-100 text-gray-800'
      }`}>
        {value}
      </span>
    ),
  },
];

// Basic usage
<DataTable
  data={users}
  columns={columns}
/>

// Advanced usage
<DataTable
  data={users}
  columns={columns}
  selectable={true}
  pagination={true}
  pageSize={10}
  striped={true}
  hover={true}
  onRowSelect={(selectedRows) => console.log(selectedRows)}
  onSortChange={(column, order) => console.log(column, order)}
/>
```

## 📖 API Reference

### InputField Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `value` | `string` | - | Input value |
| `onChange` | `(e: ChangeEvent<HTMLInputElement>) => void` | - | Change handler |
| `label` | `string` | - | Input label |
| `placeholder` | `string` | - | Placeholder text |
| `helperText` | `string` | - | Helper text below input |
| `errorMessage` | `string` | - | Error message |
| `disabled` | `boolean` | `false` | Disabled state |
| `invalid` | `boolean` | `false` | Invalid state |
| `variant` | `'filled' \| 'outlined' \| 'ghost'` | `'outlined'` | Visual variant |
| `size` | `'sm' \| 'md' \| 'lg'` | `'md'` | Input size |
| `type` | `'text' \| 'password' \| 'email' \| 'number'` | `'text'` | Input type |
| `required` | `boolean` | `false` | Required field |
| `showClearButton` | `boolean` | `false` | Show clear button |
| `showPasswordToggle` | `boolean` | `false` | Show password toggle |
| `loading` | `boolean` | `false` | Loading state |

### DataTable Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `data` | `T[]` | - | Array of data objects |
| `columns` | `Column<T>[]` | - | Column definitions |
| `loading` | `boolean` | `false` | Loading state |
| `selectable` | `boolean` | `false` | Enable row selection |
| `pagination` | `boolean` | `false` | Enable pagination |
| `pageSize` | `number` | `10` | Rows per page |
| `striped` | `boolean` | `false` | Alternating row colors |
| `hover` | `boolean` | `true` | Row hover effects |
| `compact` | `boolean` | `false` | Reduced padding |
| `emptyStateMessage` | `string` | `'No data available'` | Empty state text |
| `onRowSelect` | `(selectedRows: T[]) => void` | - | Row selection callback |
| `onSortChange` | `(column: keyof T, order: 'asc' \| 'desc') => void` | - | Sort change callback |

## 🎨 Storybook

View component documentation and interactive examples:

```bash
npm run storybook
```

This will start Storybook on `http://localhost:6006` where you can:
- Browse component variants
- Test different props and states
- View component documentation
- Copy code examples

## 🧪 Testing

Basic test files are included for both components. To set up full testing:

```bash
# Install testing dependencies
npm install --save-dev @testing-library/react @testing-library/jest-dom vitest

# Add test script to package.json
"test": "vitest"

# Run tests
npm test
```

## 🏗️ Project Structure

```
src/
├── components/
│   ├── InputField/
│   │   ├── InputField.tsx
│   │   ├── InputField.types.ts
│   │   ├── InputField.stories.tsx
│   │   ├── InputField.test.tsx
│   │   └── index.ts
│   └── DataTable/
│       ├── DataTable.tsx
│       ├── DataTable.types.ts
│       ├── DataTable.stories.tsx
│       ├── DataTable.test.tsx
│       └── index.ts
├── App.tsx
└── main.tsx
```

## 🎯 Design Decisions

### Component Architecture
- **Modular Design**: Each component is self-contained with its own types, tests, and stories
- **TypeScript First**: Full type safety with proper interfaces and generics
- **Accessibility**: ARIA labels, keyboard navigation, and semantic HTML
- **Customizable**: Extensive prop APIs for different use cases

### Styling Approach
- **TailwindCSS**: Utility-first approach for consistent design
- **Responsive**: Mobile-first design with responsive breakpoints
- **Theme Support**: Easy to customize colors and spacing
- **Dark Mode Ready**: Components support light/dark themes

### Performance Considerations
- **React.forwardRef**: Proper ref forwarding for form libraries
- **useMemo**: Optimized sorting and pagination
- **Controlled/Uncontrolled**: Support for both patterns

## 🚀 Deployment

### Build for Production
```bash
npm run build
```

### Deploy Storybook
```bash
npm run build-storybook
```

You can deploy the built Storybook to:
- **Chromatic**: Automated visual testing and review
- **Vercel**: Easy deployment with Git integration
- **Netlify**: Static site hosting
- **GitHub Pages**: Free hosting for public repos

## 🚀 Deployment

### Deploy Storybook to Vercel

1. **Build Storybook locally** (optional test):
   ```bash
   npm run build-storybook
   ```

2. **Deploy via Vercel CLI**:
   ```bash
   # Install Vercel CLI
   npm install -g vercel
   
   # Login and deploy
   vercel login
   vercel
   ```

3. **Deploy via Vercel Dashboard**:
   - Connect your GitHub repository to Vercel
   - Import this project
   - Vercel will automatically detect the `vercel.json` configuration
   - Build Command: `npm run build-storybook`
   - Output Directory: `storybook-static`

Your Storybook will be live at the provided Vercel URL!

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-component`
3. Make your changes
4. Add tests and stories
5. Run linting: `npm run lint`
6. Commit your changes: `git commit -m 'Add new component'`
7. Push to the branch: `git push origin feature/new-component`
8. Submit a pull request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- React team for the amazing framework
- Tailwind CSS for the utility-first approach
- Storybook for component documentation
- TypeScript for type safety
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...
      // Enable lint rules for React
      reactX.configs['recommended-typescript'],
      // Enable lint rules for React DOM
      reactDom.configs.recommended,
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```
