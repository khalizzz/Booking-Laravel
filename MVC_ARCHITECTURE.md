# MVC Architecture Guide

## Overview

Aplikasi Booking Lapangan telah direfactor ke struktur **MVC (Model-View-Controller)** untuk meningkatkan maintainability, scalability, dan code organization.

---

## Structure

```
client/
├── models/                    # Data models & interfaces
│   ├── User.ts               # User model
│   ├── Field.ts              # Field/Lapangan model
│   ├── Booking.ts            # Booking/Schedule model
│   └── Invoice.ts            # Invoice/Payment model
│
├── controllers/              # Business logic & state management
│   ├── AuthController.ts     # Authentication logic
│   ├── FieldController.ts    # Field management logic
│   ├── BookingController.ts  # Booking logic
│   └── InvoiceController.ts  # Payment/Invoice logic
│
├── services/                 # Utilities & API communication
│   ├── api.ts               # API client
│   ├── validation.ts        # Validation utilities
│   └── storage.ts           # localStorage utilities
│
├── views/                    # UI Components & Pages
│   ├── pages/               # Route pages
│   │   ├── Welcome.tsx
│   │   ├── Login.tsx
│   │   ├── Register.tsx
│   │   ├── Dashboard.tsx
│   │   ├── Booking.tsx
│   │   ├── Jadwal.tsx
│   │   └── Pembayaran.tsx
│   └── components/          # Reusable components
│       ├── layout/
│       └── common/
│
├── contexts/                # React context (Auth)
├── routes/                  # Route configuration
└── App.tsx                  # Main app entry
```

---

## Layer Responsibilities

### Models (Data Layer)
**File:** `client/models/*.ts`

Defines TypeScript interfaces and types for data structures:
- User authentication
- Sports fields
- Bookings
- Invoices

```typescript
export interface User {
  id: string;
  email: string;
  name: string;
}
```

---

### Controllers (Business Logic Layer)
**File:** `client/controllers/*.ts`

Contains all business logic, data manipulation, and calculations:

```typescript
import { AuthController } from '@/controllers/AuthController';

const authController = new AuthController();
const result = await authController.login(email, password);
```

**Available Controllers:**
1. **AuthController** - Login, Register, Logout
2. **FieldController** - Search, Filter, Get Fields
3. **BookingController** - Create, Cancel, Reschedule Bookings
4. **InvoiceController** - Create, Payment, Get Invoices

---

### Services (Utility Layer)
**File:** `client/services/*.ts`

Provides reusable utilities for API calls and validations:

```typescript
import { ValidationService } from '@/services/validation';
import { StorageService } from '@/services/storage';
import { apiService } from '@/services/api';

// Validation
ValidationService.validateEmail('user@example.com');

// Storage
StorageService.setItem('key', value);
const data = StorageService.getItem('key');

// API
const response = await apiService.get('/endpoint');
```

---

### Views (Presentation Layer)
**File:** `client/views/pages/*.tsx` & `client/views/components/*.tsx`

React components that use controllers to display data:

```typescript
import { fieldController } from '@/controllers/FieldController';

export default function BookingPage() {
  const [fields, setFields] = useState([]);

  useEffect(() => {
    const result = fieldController.getFields({ type: 'Futsal' });
    setFields(result.fields);
  }, []);

  return (
    <div>
      {fields.map(field => (
        <FieldCard key={field.id} field={field} />
      ))}
    </div>
  );
}
```

---

## Usage Examples

### Example 1: Using AuthController in Login Page

```typescript
import { authController } from '@/controllers/AuthController';
import { useNavigate } from 'react-router-dom';

export default function LoginPage() {
  const navigate = useNavigate();

  const handleLogin = async (email: string, password: string) => {
    try {
      const { user } = await authController.login({ email, password });
      authController.saveUser(user);
      navigate('/');
    } catch (error) {
      console.error(error.message);
    }
  };

  return (
    // JSX
  );
}
```

### Example 2: Using FieldController in Booking Page

```typescript
import { fieldController } from '@/controllers/FieldController';
import { useState, useEffect } from 'react';

export default function BookingPage() {
  const [fields, setFields] = useState([]);

  useEffect(() => {
    const result = fieldController.getFields({
      type: 'Futsal',
      sortBy: 'price-low'
    });
    setFields(result.fields);
  }, []);

  return (
    // Display fields
  );
}
```

### Example 3: Using BookingController in Schedule Page

```typescript
import { bookingController } from '@/controllers/BookingController';

export default function SchedulePage() {
  const userId = '1'; // From auth context
  const bookings = bookingController.getBookings(userId, { status: 'upcoming' });
  const stats = bookingController.getBookingStats(userId);

  return (
    // Display bookings
  );
}
```

### Example 4: Using ValidationService

```typescript
import { ValidationService } from '@/services/validation';

const email = 'user@example.com';
if (!ValidationService.validateEmail(email)) {
  console.log('Email tidak valid');
}
```

---

## Benefits of MVC Architecture

✅ **Separation of Concerns** - Setiap layer punya tanggung jawab spesifik
✅ **Reusability** - Controllers dan services bisa dipakai di banyak components
✅ **Testability** - Business logic bisa di-test tanpa UI
✅ **Maintainability** - Mudah menemukan dan update code
✅ **Scalability** - Easy to add new features
✅ **Type Safety** - TypeScript interfaces untuk semua data

---

## Migration from Old Structure

### Old Way (Component-based)
```typescript
// Semua logic di component
export default function BookingPage() {
  const [fields, setFields] = useState([]);
  
  useEffect(() => {
    // Filter, sort, fetch logic di sini
    fetch('/api/fields')...
  }, []);
}
```

### New Way (MVC)
```typescript
// Logic di controller
const result = fieldController.getFields({ type: 'Futsal' });

// Component hanya handle display
export default function BookingPage() {
  const [fields, setFields] = useState([]);
  
  useEffect(() => {
    setFields(fieldController.getFields().fields);
  }, []);
}
```

---

## Next Steps

1. **Refactor existing pages** to use controllers
2. **Extract business logic** from components to controllers
3. **Use validators** from ValidationService
4. **Replace API calls** with ApiService
5. **Store data** with StorageService

---

## Additional Resources

- TypeScript Documentation: https://www.typescriptlang.org/
- React Best Practices: https://react.dev/
- Design Patterns: https://refactoring.guru/design-patterns

