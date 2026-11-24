# Mini Banking Dashboard: Walkthrough

A five-milestone refresher on modern front end: React, Chakra UI v3, React Hook Form, and React Router. Plain JavaScript, fake data, real patterns.

**What changed in this version**

- Accounts now come in three types: **checking, savings, and credit card**, modeled on a real bank portal.

- Credit cards have a current balance, pending, and credit limit. **Available credit is derived, never stored.**

- Setup now assumes you installed Chakra's snippets (`Provider` wrapper).

- The transfer rules in Milestone 4 depend on account type (you can pay a card, but not transfer money out of one).

**How to use this file**

- Work one milestone at a time. Each has a goal, concepts, hints, small snippets, checkpoints, and a collapsed **Stuck? Reveal solution** section.

- Try it yourself first. Open the solution only after you have been stuck for a while, or after you have a working version and want to compare.

- Paste me your code whenever you are stuck or want a review. Tell me what you expected and what actually happened. I will steer with questions and hints instead of handing over fixes.

- **Bare minimum for a session: Milestone 1 alone counts as done.**

**Progress**

- [ ] 1. The shell

- [ ] 2. Accounts from data (including the account model)

- [ ] 3. Transactions table with filter

- [ ] 4. Transfer form

- [ ] 5. Routing and fake API

> **Version note:** the code below targets Chakra UI **v3** (compound components like `Card.Root`, `Table.Root`, `Field.Root`). Chakra's API moved a lot between v2 and v3, so if something here does not match what you see, check the docs at chakra-ui.com. Do not trust old blog posts or Stack Overflow answers for Chakra; most describe v2. I wrote this without checking the live docs, so treat prop names as a starting point and verify when something errors.

------------------------------------------------------------------------

## Setup (do this once)

``` bash
npm create vite@latest mini-bank -- --template react
cd mini-bank
npm install
npm install @chakra-ui/react @emotion/react
npx @chakra-ui/cli snippet add        # you have already done this step
npm run dev
```

Later milestones add packages when you need them:

``` bash
npm install react-hook-form      # Milestone 4
npm install react-router-dom     # Milestone 5
```

**Clean up the Vite defaults.** The starter template ships CSS that will fight Chakra:

- Delete `src/App.css`.

- Empty out `src/index.css` (or delete it and remove its import from `main.jsx`). The default one centers `body` with flexbox and sets dark-mode colors, which will make your layout look broken.

- Delete the demo content inside `App.jsx`.

**About the snippets.** They add files under `src/components/ui/`. You only need one of them for now: `provider` (check the file extension; it should be `.jsx` in a JS project). It wraps `ChakraProvider` with `value={defaultSystem}` plus color mode support (light/dark following the system theme). Keep importing the compound components (`Card`, `Table`, `Field`, `NativeSelect`) from `@chakra-ui/react` as this walkthrough does. Some snippets (`field`, `native-select`) are wrappers with a different API; do not mix the two styles in one form.

### Target file structure (by the end)

    src/
      main.jsx
      App.jsx
      api/
        fakeApi.js
      components/
        ui/                    (Chakra snippets, generated)
        Header.jsx
        AccountCard.jsx
        TransactionsTable.jsx
        TransferForm.jsx
      data/
        accounts.js
        transactions.js
      pages/
        Dashboard.jsx
        Transactions.jsx
        Transfer.jsx
      utils/
        money.js
        accounts.js

You will not create all of these up front. Each milestone tells you which files to add.

### The data model (read this before Milestone 2)

Modeled on how a real bank portal presents accounts.

``` js
// checking or savings
{ id: "chk", type: "checking", name: "Checking", last4: "4821", balance: 2450.75, pending: 120.5 }

// credit card
{ id: "crd", type: "credit", name: "Credit Card", last4: "1177", balance: 640.2, pending: 85, creditLimit: 5000 }

// transaction
{ id: 1, date: "2026-11-20", description: "Grocery Store", amount: 54.3, type: "debit", accountId: "chk" }
```

What the fields mean:

<div class="tableWrapper">

|               |                               |                                    |
|---------------|-------------------------------|------------------------------------|
| Field         | Checking / Savings            | Credit card                        |
| `balance`     | money in the account (posted) | **amount you owe** (posted)        |
| `pending`     | money on hold, not yet posted | charges authorized, not yet posted |
| `creditLimit` | not present                   | maximum you can owe                |

</div>

**Derived, never stored:**

- Checking / Savings: `available = balance - pending`

- Credit card: `available credit = creditLimit - balance - pending`

If you stored `available` as a field, every transfer would need to remember to update it, and sooner or later it would drift out of sync. Compute it from the real data every time you render. This is the same idea as the filtered list in Milestone 3: store the minimum, derive the rest.

**Transactions:** `amount` is always positive and `type` is `"debit"` or `"credit"`. For checking and savings, debit is money out and credit is money in. For a credit card, debit is a charge (purchase) and credit is a payment or refund. In every case, "debit" means money going out of your pocket and "credit" means money coming back to you.

------------------------------------------------------------------------

## Milestone 1: The shell

**Goal:** a Vite app wrapped in the provider, with a header and three account cards showing hardcoded balances.

**Concepts:** components, props, Chakra layout primitives.

**Files:** `main.jsx`, `App.jsx`, `components/Header.jsx`, `components/AccountCard.jsx`

Keep this milestone simple. The card takes just `name`, `last4`, and `balance`. The richer card comes in Milestone 2.

### Steps and hints

1.  **Wrap the app in the provider.** In `main.jsx`, import `Provider` from `./components/ui/provider` and wrap `<App />` with it. Open that file and read it. It is short, and it shows what is going on: `ChakraProvider` with `value={defaultSystem}`.

2.  **Build** `Header`**.** A `Box` (as a `header`) containing a `Flex` with a title on the left and some text on the right. Think about `justify`, `align`, `px`, `py`, `bg`, `color`.

3.  **Build** `AccountCard`**.** It takes props (`name`, `last4`, `balance`) and renders a `Card.Root` with a `Card.Body` inside. Destructure props in the function signature.

4.  **Lay out in** `App`**.** Header on top, then a `Container` holding a `SimpleGrid` with three `AccountCard`s. Use responsive values: `columns={{ base: 1, md: 3 }}`.

5.  Hardcode three cards (Checking, Savings, Credit Card) for now. Yes, it is repetitive. That repetition is the point of Milestone 2.

### Checkpoints

- [ ] Three cards render in a row on a wide window and stack on a narrow one.

- [ ] The header spans the width with the title and text on opposite sides.

- [ ] `AccountCard` is a single component used three times, not three copies of JSX.

- [ ] No console errors.

### Common pitfalls

- Blank page with a console error about a missing system or `value`: the provider is not wrapping the app, or you used `ChakraProvider` directly without `value={defaultSystem}`.

- Layout is weirdly centered or dark: Vite's default `index.css` is still active.

- Using `<Card>` directly instead of `<Card.Root>`: that is v2 syntax.

<details> <summary><strong>Stuck? Reveal solution</strong></summary>

`src/main.jsx`

``` jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { Provider } from "./components/ui/provider";
import App from "./App.jsx";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <Provider>
      <App />
    </Provider>
  </StrictMode>
);
```

If you did not install the snippets, the equivalent is:

``` jsx
import { ChakraProvider, defaultSystem } from "@chakra-ui/react";
// ...
<ChakraProvider value={defaultSystem}>
  <App />
</ChakraProvider>
```

`src/components/Header.jsx`

``` jsx
import { Box, Flex, Heading, Text } from "@chakra-ui/react";

export default function Header() {
  return (
    <Box as="header" bg="blue.600" color="white" py="4" px="6">
      <Flex maxW="6xl" mx="auto" justify="space-between" align="center">
        <Heading size="lg">Mini Bank</Heading>
        <Text>Welcome back, Alex</Text>
      </Flex>
    </Box>
  );
}
```

`src/components/AccountCard.jsx`

``` jsx
import { Card, Heading, Text } from "@chakra-ui/react";

export default function AccountCard({ name, last4, balance }) {
  return (
    <Card.Root>
      <Card.Body gap="2">
        <Text color="fg.muted" fontSize="sm">{name}</Text>
        <Heading size="2xl">${balance.toLocaleString()}</Heading>
        <Text fontSize="xs" color="fg.muted">•••• {last4}</Text>
      </Card.Body>
    </Card.Root>
  );
}
```

`src/App.jsx`

``` jsx
import { Box, Container, SimpleGrid } from "@chakra-ui/react";
import Header from "./components/Header";
import AccountCard from "./components/AccountCard";

export default function App() {
  return (
    <Box minH="100vh" bg="bg.muted">
      <Header />
      <Container maxW="6xl" py="8">
        <SimpleGrid columns={{ base: 1, md: 3 }} gap="6">
          <AccountCard name="Checking" last4="4821" balance={2450.75} />
          <AccountCard name="Savings" last4="9034" balance={12800} />
          <AccountCard name="Credit Card" last4="1177" balance={640.2} />
        </SimpleGrid>
      </Container>
    </Box>
  );
}
```

</details>

------------------------------------------------------------------------

## Milestone 2: Accounts from data

**Goal:** move the accounts into their own file, render the cards with `.map()`, then upgrade the model so credit cards show current balance, pending, and available credit.

**Concepts:** mapping lists, `key`, keeping data out of the UI, derived data, conditional rendering, small utility functions.

**Files:** new `data/accounts.js`, new `utils/money.js`, new `utils/accounts.js`, edit `components/AccountCard.jsx`, edit `App.jsx`

This milestone has two parts. Do Part A first and confirm it works before starting Part B.

### Part A: data and `.map()`

1.  Create `data/accounts.js` exporting an array of three account objects. Start with the fields `id`, `name`, `last4`, `balance`.

2.  In `App.jsx`, import the array and replace the three hardcoded cards with one `accounts.map(...)`.

3.  Every element returned from `.map()` needs a `key`. What value is unique and stable for each account? (Hint: not the array index, and it is already in your data.)

**Part A checkpoints**

- [ ] `App.jsx` contains no balances, names, or account numbers.

- [ ] Add a fourth object to `accounts.js`; a fourth card appears with no UI code changes.

- [ ] No "each child in a list should have a unique key" warning in the console.

### Part B: the real account model

1.  Update `accounts.js` to the model in "The data model" above: add `type` and `pending` to every account, and `creditLimit` to the credit card.

2.  Create `utils/money.js` with a `money(n)` function (currency formatting) and a `round2(n)` function (round to 2 decimals).

3.  Create `utils/accounts.js` with `getAvailable(account)`. It needs to branch on `account.type` because the formula differs for credit cards. Round the result with `round2`.

4.  Change `AccountCard` to take a single `account` prop instead of separate props. With this many fields, passing the object is cleaner. Update the `.map()` accordingly.

5.  In the card:

    - The big headline number is the **available** amount, labeled "Available balance" (checking/savings) or "Available credit" (credit card).

    - Below it, rows for **Current balance** and **Pending**.

    - Credit cards also show **Credit limit**.

    - Decide how to handle the branching: one component with conditions, or separate component per account type. Pick one and be able to say why.

**Part B checkpoints**

- [ ] Credit card headline equals `creditLimit - balance - pending` (check: 5000 - 640.20 - 85 = 4,274.80).

- [ ] Checking headline equals `balance - pending`.

- [ ] Credit card shows a credit limit row; checking and savings do not.

- [ ] No `available` field exists anywhere in your data file.

- [ ] Changing a `pending` value in the data file changes the headline number with no other edits.

### Common pitfalls

- Using `key={index}`. It appears to work until you reorder, filter, or delete items, and then state gets attached to the wrong row. Always prefer a real id.

- Forgetting `return` (or the parentheses) inside the map callback, so nothing renders.

- Putting `key` on the component's inner element instead of on the element returned from `.map()`.

- Storing `available` in the data "to save work". See the data model section for why not.

- Confusing the sign for credit cards. `balance` on a credit card is a positive number meaning **owed**. Keep that consistent everywhere.

<details> <summary><strong>Stuck? Reveal solution</strong></summary>

`src/data/accounts.js`

``` js
export const accounts = [
  {
    id: "chk",
    type: "checking",
    name: "Checking",
    last4: "4821",
    balance: 2450.75,
    pending: 120.5,
  },
  {
    id: "sav",
    type: "savings",
    name: "Savings",
    last4: "9034",
    balance: 12800,
    pending: 0,
  },
  {
    id: "crd",
    type: "credit",
    name: "Credit Card",
    last4: "1177",
    balance: 640.2,
    pending: 85,
    creditLimit: 5000,
  },
];
```

`src/utils/money.js`

``` js
export const money = (n) =>
  n.toLocaleString("en-US", { style: "currency", currency: "USD" });

export const round2 = (n) => Math.round(n * 100) / 100;
```

`src/utils/accounts.js`

``` js
import { round2 } from "./money";

// Derived, never stored.
export function getAvailable(account) {
  if (account.type === "credit") {
    return round2(account.creditLimit - account.balance - account.pending);
  }
  return round2(account.balance - account.pending);
}
```

`src/components/AccountCard.jsx`

``` jsx
import { Card, Heading, HStack, Stack, Text } from "@chakra-ui/react";
import { money } from "../utils/money";
import { getAvailable } from "../utils/accounts";

function Row({ label, value }) {
  return (
    <HStack justify="space-between">
      <Text fontSize="sm" color="fg.muted">{label}</Text>
      <Text fontSize="sm">{value}</Text>
    </HStack>
  );
}

export default function AccountCard({ account }) {
  const { type, name, last4, balance, pending, creditLimit } = account;
  const isCredit = type === "credit";

  return (
    <Card.Root>
      <Card.Body gap="4">
        <Stack gap="0">
          <Text fontSize="sm" color="fg.muted">
            {name} •••• {last4}
          </Text>
          <Heading size="2xl">{money(getAvailable(account))}</Heading>
          <Text fontSize="xs" color="fg.muted">
            {isCredit ? "Available credit" : "Available balance"}
          </Text>
        </Stack>

        <Stack gap="1">
          <Row label="Current balance" value={money(balance)} />
          <Row label="Pending" value={money(pending)} />
          {isCredit && <Row label="Credit limit" value={money(creditLimit)} />}
        </Stack>
      </Card.Body>
    </Card.Root>
  );
}
```

`src/App.jsx`

``` jsx
import { Box, Container, SimpleGrid } from "@chakra-ui/react";
import Header from "./components/Header";
import AccountCard from "./components/AccountCard";
import { accounts } from "./data/accounts";

export default function App() {
  return (
    <Box minH="100vh" bg="bg.muted">
      <Header />
      <Container maxW="6xl" py="8">
        <SimpleGrid columns={{ base: 1, md: 3 }} gap="6">
          {accounts.map((account) => (
            <AccountCard key={account.id} account={account} />
          ))}
        </SimpleGrid>
      </Container>
    </Box>
  );
}
```

</details>

------------------------------------------------------------------------

## Milestone 3: Transactions table

**Goal:** a table of fake transactions with a filter control: All, Debit, Credit.

**Concepts:** `useState`, filtering an array, conditional rendering, derived data.

**Files:** new `data/transactions.js`, new `components/TransactionsTable.jsx`, edit `App.jsx`

### Steps and hints

1.  Create `data/transactions.js` with around 10 transactions in the shape above. Mix debits and credits across all three accounts, including a few credit card charges and a card payment.

2.  Build `TransactionsTable`. The structure in Chakra v3 is `Table.Root` \> `Table.Header` \> `Table.Row` \> `Table.ColumnHeader`, then `Table.Body` \> `Table.Row` \> `Table.Cell`.

3.  Add state: `const [filter, setFilter] = useState("all")`. The three filter buttons call `setFilter`.

4.  **Do not store the filtered list in state.** Compute it during render from `transactions` and `filter`. State is the minimum needed (`filter`); everything else is derived.

5.  Show visual feedback for the active filter (for example `variant="solid"` vs `"outline"` on the buttons).

6.  Conditional rendering: if the filtered list is empty, show a "No transactions" message instead of an empty table.

7.  Polish: right-align the amount column, show debits in red and credits in green, and format with the `money` helper from Milestone 2.

### Checkpoints

- [ ] Clicking each filter updates the table immediately.

- [ ] The active filter is visually distinct.

- [ ] Only one piece of state (`filter`) exists in the component.

- [ ] Temporarily change the filter code so it matches nothing and confirm the empty message shows.

- [ ] You reused `money` from `utils/money.js` instead of writing a second formatter.

### Common pitfalls

- Calling `setFilter("debit")` directly in the JSX body instead of inside `onClick={() => ...}`; this causes an infinite re-render loop.

- Filtering with `=` instead of `===`.

- Mutating the imported `transactions` array (for example with `.sort()` or `.splice()`). `.filter()` returns a new array; `.sort()` mutates, so copy first if you add sorting later.

### Stretch

- Add an **Account** column (look up the account name from `accountId`).

- Add a `status` field (`"pending"` or `"posted"`) and show it as a `Badge`.

<details> <summary><strong>Stuck? Reveal solution</strong></summary>

`src/data/transactions.js`

``` js
export const transactions = [
  { id: 1, date: "2026-11-20", description: "Grocery Store", amount: 54.3, type: "debit", accountId: "chk" },
  { id: 2, date: "2026-11-19", description: "Salary", amount: 3200, type: "credit", accountId: "chk" },
  { id: 3, date: "2026-11-18", description: "Electric Bill", amount: 89.99, type: "debit", accountId: "chk" },
  { id: 4, date: "2026-11-17", description: "Interest", amount: 12.4, type: "credit", accountId: "sav" },
  { id: 5, date: "2026-11-16", description: "Online Store", amount: 85, type: "debit", accountId: "crd" },
  { id: 6, date: "2026-11-15", description: "Coffee Shop", amount: 4.75, type: "debit", accountId: "chk" },
  { id: 7, date: "2026-11-14", description: "Airline", amount: 250, type: "debit", accountId: "crd" },
  { id: 8, date: "2026-11-12", description: "Card Payment", amount: 200, type: "credit", accountId: "crd" },
  { id: 9, date: "2026-11-10", description: "Refund", amount: 35, type: "credit", accountId: "chk" },
  { id: 10, date: "2026-11-08", description: "Savings Deposit", amount: 500, type: "credit", accountId: "sav" },
];
```

`src/components/TransactionsTable.jsx`

``` jsx
import { useState } from "react";
import { Box, Button, HStack, Table, Text } from "@chakra-ui/react";
import { transactions } from "../data/transactions";
import { money } from "../utils/money";

const FILTERS = ["all", "debit", "credit"];

export default function TransactionsTable() {
  const [filter, setFilter] = useState("all");

  // derived, not state
  const visible =
    filter === "all"
      ? transactions
      : transactions.filter((t) => t.type === filter);

  return (
    <Box>
      <HStack mb="4">
        {FILTERS.map((f) => (
          <Button
            key={f}
            size="sm"
            textTransform="capitalize"
            variant={filter === f ? "solid" : "outline"}
            onClick={() => setFilter(f)}
          >
            {f}
          </Button>
        ))}
      </HStack>

      {visible.length === 0 ? (
        <Text color="fg.muted">No transactions.</Text>
      ) : (
        <Table.Root size="sm" variant="outline">
          <Table.Header>
            <Table.Row>
              <Table.ColumnHeader>Date</Table.ColumnHeader>
              <Table.ColumnHeader>Description</Table.ColumnHeader>
              <Table.ColumnHeader>Type</Table.ColumnHeader>
              <Table.ColumnHeader textAlign="end">Amount</Table.ColumnHeader>
            </Table.Row>
          </Table.Header>
          <Table.Body>
            {visible.map((t) => (
              <Table.Row key={t.id}>
                <Table.Cell>{t.date}</Table.Cell>
                <Table.Cell>{t.description}</Table.Cell>
                <Table.Cell textTransform="capitalize">{t.type}</Table.Cell>
                <Table.Cell
                  textAlign="end"
                  color={t.type === "debit" ? "red.600" : "green.600"}
                >
                  {t.type === "debit" ? "-" : "+"}
                  {money(t.amount)}
                </Table.Cell>
              </Table.Row>
            ))}
          </Table.Body>
        </Table.Root>
      )}
    </Box>
  );
}
```

In `App.jsx`, render `<TransactionsTable />` below the grid, wrapped in a `Box mt="10"` with a `Heading`.

</details>

------------------------------------------------------------------------

## Milestone 4: Transfer form

**Goal:** a React Hook Form transfer form with validation. On submit, update the balances in state.

**Concepts:** controlled vs uncontrolled forms, validation rules, **lifting state up**, immutable updates, rules that depend on data.

**Files:** new `components/TransferForm.jsx`, edit `App.jsx`

### The design decision: where state lives

The form needs to know the balances (to validate), and the account cards need to show the new balances (after submit). Two components need the same data, so the state has to live in their closest common parent: `App`.

    App  (owns accounts state)
     ├── AccountCard × N   (reads account)
     └── TransferForm      (reads accounts, calls onTransfer)

`TransferForm` does not change state itself. `App` passes it a function (`onTransfer`) and the form calls it on submit. This "data down, events up" pattern is the core of React.

### The business rules

Real portals do not let you transfer money out of a credit card (that would be a cash advance), but you can pay one. So:

<div class="tableWrapper">

|              |                              |                                                       |
|--------------|------------------------------|-------------------------------------------------------|
| Account type | Can be the **From** account? | If it is the **To** account, its `balance` changes by |
| checking     | yes                          | `+ amount`                                            |
| savings      | yes                          | `+ amount`                                            |
| credit card  | **no**                       | `- amount` (a payment reduces what you owe)           |

</div>

Validation rules for **Amount**:

1.  Required.

2.  Must be a number (inputs always give you strings).

3.  Must be greater than zero.

4.  Must not exceed the **available** amount of the From account. Use `getAvailable`, not `balance`, because pending holds count.

5.  If the To account is a credit card, must not exceed what is owed on it (`balance`). No overpaying in this project.

Validation rule for **To**: it must differ from From.

Transfers post immediately in this project, so `pending` never changes.

### Steps and hints

1.  `npm install react-hook-form`.

2.  In `App`, replace direct use of the imported array with `const [accounts, setAccounts] = useState(initialAccounts)`. Rename the import so the names do not clash.

3.  Write `handleTransfer(fromId, toId, amount)` in `App`. It must produce a **new** array using `.map()` and new objects via spread. Never do `account.balance -= amount`. The To account needs the credit-card branch from the table above.

4.  In `TransferForm`, call `useForm()` and pull out `register`, `handleSubmit`, `getValues`, `reset`, and `formState: { errors }`.

5.  Fields: **From** (select, no credit cards in this list), **To** (select, all accounts), **Amount** (input).

6.  Show the available amount in the From options so the person can see what they are working with.

7.  Wire errors to Chakra's `Field.Root invalid={...}` and `Field.ErrorText`.

8.  After a successful submit, `reset` the amount.

### Useful snippet (the shape of a validated field)

``` jsx
<Field.Root invalid={!!errors.amount}>
  <Field.Label>Amount</Field.Label>
  <Input
    {...register("amount", {
      required: "Amount is required",
      validate: {
        isNumber: (v) => !Number.isNaN(Number(v)) || "Must be a number",
        // more rules here
      },
    })}
  />
  <Field.ErrorText>{errors.amount?.message}</Field.ErrorText>
</Field.Root>
```

Hint for the account-dependent rules: inside `validate`, `getValues("fromId")` and `getValues("toId")` give you the current selections, and `accounts.find(...)` gives you the objects.

### Checkpoints

- [ ] Empty amount shows an error and does not submit.

- [ ] Typing `abc` shows the number error.

- [ ] Credit card is not in the From list.

- [ ] An amount above the From account's **available** amount is rejected (try the checking account with its pending hold).

- [ ] Paying more than the card's current balance is rejected.

- [ ] From and To cannot be the same account.

- [ ] Pay the card \$100 from checking: checking's current balance **and** available both drop by 100, the card's current balance drops by 100, and its available credit **rises** by 100.

- [ ] Transfer from checking to savings: checking down, savings up.

- [ ] You never mutated the original array (add a `console.log` to confirm if unsure).

### Common pitfalls

- Mutating state (`accounts[0].balance -= x`). React will not see the change and the UI will not update.

- Forgetting that `register` values are strings: `"100" + 50` gives `"10050"`. Convert early with `Number`.

- Getting the credit card sign backwards. Paying the card **subtracts** from `balance` because `balance` is what you owe.

- Floating-point drift: `0.1 + 0.2 !== 0.3`. Round with `round2` after each change. In real banking code you would store integer cents. Worth remembering for Greenwich.

- Validation does not re-run on Amount when From or To changes, so a stale error or a stale pass can appear. See stretch below.

### Stretch

- Make changing From or To re-validate Amount. Look up the `deps` option on `register`, or the `trigger` function.

- Show a success message after a transfer.

<details> <summary><strong>Stuck? Reveal solution</strong></summary>

`src/components/TransferForm.jsx`

``` jsx
import { useForm } from "react-hook-form";
import { Button, Field, Input, NativeSelect, Stack } from "@chakra-ui/react";
import { getAvailable } from "../utils/accounts";
import { money } from "../utils/money";

export default function TransferForm({ accounts, onTransfer }) {
  const fromAccounts = accounts.filter((a) => a.type !== "credit");
  const findAccount = (id) => accounts.find((a) => a.id === id);

  const {
    register,
    handleSubmit,
    getValues,
    reset,
    formState: { errors },
  } = useForm({
    defaultValues: {
      fromId: fromAccounts[0].id,
      toId: accounts.find((a) => a.id !== fromAccounts[0].id).id,
      amount: "",
    },
  });

  const onSubmit = ({ fromId, toId, amount }) => {
    onTransfer(fromId, toId, Number(amount));
    reset({ fromId, toId, amount: "" });
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      <Stack gap="4" maxW="md">
        <Field.Root>
          <Field.Label>From</Field.Label>
          <NativeSelect.Root>
            <NativeSelect.Field {...register("fromId")}>
              {fromAccounts.map((a) => (
                <option key={a.id} value={a.id}>
                  {a.name} (available {money(getAvailable(a))})
                </option>
              ))}
            </NativeSelect.Field>
            <NativeSelect.Indicator />
          </NativeSelect.Root>
        </Field.Root>

        <Field.Root invalid={!!errors.toId}>
          <Field.Label>To</Field.Label>
          <NativeSelect.Root>
            <NativeSelect.Field
              {...register("toId", {
                validate: (v) =>
                  v !== getValues("fromId") || "Choose a different account",
              })}
            >
              {accounts.map((a) => (
                <option key={a.id} value={a.id}>
                  {a.name}
                  {a.type === "credit" ? " (payment)" : ""}
                </option>
              ))}
            </NativeSelect.Field>
            <NativeSelect.Indicator />
          </NativeSelect.Root>
          <Field.ErrorText>{errors.toId?.message}</Field.ErrorText>
        </Field.Root>

        <Field.Root invalid={!!errors.amount}>
          <Field.Label>Amount</Field.Label>
          <Input
            placeholder="0.00"
            {...register("amount", {
              required: "Amount is required",
              validate: {
                isNumber: (v) =>
                  !Number.isNaN(Number(v)) || "Must be a number",
                positive: (v) => Number(v) > 0 || "Must be greater than 0",
                withinAvailable: (v) => {
                  const from = findAccount(getValues("fromId"));
                  return (
                    Number(v) <= getAvailable(from) ||
                    "Exceeds available balance"
                  );
                },
                notOverpaying: (v) => {
                  const to = findAccount(getValues("toId"));
                  if (to.type !== "credit") return true;
                  return (
                    Number(v) <= to.balance || "Payment exceeds amount owed"
                  );
                },
              },
            })}
          />
          <Field.ErrorText>{errors.amount?.message}</Field.ErrorText>
        </Field.Root>

        <Button type="submit" colorPalette="blue">
          Transfer
        </Button>
      </Stack>
    </form>
  );
}
```

`src/App.jsx`

``` jsx
import { useState } from "react";
import { Box, Container, Heading, SimpleGrid } from "@chakra-ui/react";
import Header from "./components/Header";
import AccountCard from "./components/AccountCard";
import TransactionsTable from "./components/TransactionsTable";
import TransferForm from "./components/TransferForm";
import { accounts as initialAccounts } from "./data/accounts";
import { round2 } from "./utils/money";

export default function App() {
  const [accounts, setAccounts] = useState(initialAccounts);

  const handleTransfer = (fromId, toId, amount) => {
    setAccounts((prev) =>
      prev.map((a) => {
        if (a.id === fromId) {
          return { ...a, balance: round2(a.balance - amount) };
        }
        if (a.id === toId) {
          // paying a credit card reduces what you owe
          const delta = a.type === "credit" ? -amount : amount;
          return { ...a, balance: round2(a.balance + delta) };
        }
        return a;
      })
    );
  };

  return (
    <Box minH="100vh" bg="bg.muted">
      <Header />
      <Container maxW="6xl" py="8">
        <SimpleGrid columns={{ base: 1, md: 3 }} gap="6">
          {accounts.map((a) => (
            <AccountCard key={a.id} account={a} />
          ))}
        </SimpleGrid>

        <Box mt="10">
          <Heading size="lg" mb="4">Transfer money</Heading>
          <TransferForm accounts={accounts} onTransfer={handleTransfer} />
        </Box>

        <Box mt="10">
          <Heading size="lg" mb="4">Transactions</Heading>
          <TransactionsTable />
        </Box>
      </Container>
    </Box>
  );
}
```

Why the functional form `setAccounts((prev) => ...)`: the new state depends on the previous state, so passing a function guarantees you are working with the latest value.

</details>

------------------------------------------------------------------------

## Milestone 5: Routing and fake API

**Goal:** split the app into pages with React Router, and load transactions through a fake async fetch with loading and error states.

**Concepts:** routing, shared layout, `useEffect`, async data, loading/error/success states, effect cleanup.

**Files:** new `api/fakeApi.js`, new `pages/Dashboard.jsx`, `pages/Transactions.jsx`, `pages/Transfer.jsx`; edit `main.jsx`, `App.jsx`, `Header.jsx`, `TransactionsTable.jsx`

### The design decisions

1.  **Where does** `accounts` **state live now?** Pages unmount when you navigate away, so any state inside a page is lost. The balances must survive navigation, so they stay in `App`, which sits above the `<Routes>`. Pages receive what they need as props.

2.  **Who loads the transactions?** The `Transactions` page fetches on mount. The table becomes a "dumb" component that receives `transactions` as a prop. The filter state can stay inside the table.

3.  **Three states, not two.** A fetch has `loading`, `error`, and `success`. Model that explicitly instead of juggling several booleans.

### Steps and hints

1.  `npm install react-router-dom`.

2.  In `main.jsx`, wrap `<App />` in `<BrowserRouter>`. (Inside or outside the `Provider` both work; pick one and be consistent.)

3.  Create `api/fakeApi.js` exporting `fetchTransactions()`. It returns a Promise that resolves with your transactions array after a delay (`setTimeout`, about 800 ms). Give it an option to reject so you can test the error path.

4.  In `App`, define `<Routes>` with routes for `/`, `/transactions`, `/transfer`, and a catch-all `*` for not found.

5.  Turn the header into navigation using `NavLink` from React Router. In Chakra v3 you combine components with `asChild`: `<Link asChild><NavLink to="/">Home</NavLink></Link>`.

6.  Write the `Transactions` page:

    - state for `transactions`, `status` (`"loading"` \| `"success"` \| `"error"`), and an error message

    - a `useEffect` with an empty dependency array that calls `fetchTransactions()`

    - **cleanup:** return a function from the effect that sets an `ignore` flag so you do not set state after the component unmounts or after a StrictMode double-run

    - render a `Spinner` while loading, an `Alert` on error, the table on success

7.  Change `TransactionsTable` to take `transactions` as a prop instead of importing the data.

8.  `Dashboard` renders the account cards (reusing the `account={a}` pattern). `Transfer` renders the form.

### Useful snippet (the effect pattern)

``` jsx
useEffect(() => {
  let ignore = false;
  setStatus("loading");

  fetchTransactions()
    .then((data) => {
      if (!ignore) { /* set data + success */ }
    })
    .catch((err) => {
      if (!ignore) { /* set error message + error */ }
    });

  return () => { ignore = true; };
}, []);
```

### Checkpoints

- [ ] Navigating between pages works without a full page reload, and the URL changes.

- [ ] The active nav link is visibly highlighted (hint: `NavLink` adds `aria-current="page"` to the active link; style that).

- [ ] Pay the credit card on the Transfer page, go to Dashboard: the new balances are there. Navigate around and come back: still there.

- [ ] Transactions show a spinner for about a second, then the table.

- [ ] Make the fake API reject: you see an error alert, not a blank screen.

- [ ] Visiting `/nonsense` shows a not-found message.

- [ ] Refreshing the browser on `/transactions` still works (Vite's dev server handles this; in production you need a server fallback to `index.html`, which is a good thing to know for deployment).

### Common pitfalls

- Missing the dependency array on `useEffect`: the effect runs after every render, and since it sets state, you get an infinite fetch loop.

- Seeing the fetch run twice in development: that is React StrictMode intentionally mounting, unmounting, and remounting. It is the reason cleanup matters. It does not happen in production.

- Putting `accounts` state inside `Dashboard`: it resets whenever you navigate away.

- Using plain `<a href>` for navigation: it triggers a full reload and wipes all state.

### Stretch

- Add a **Retry** button on the error state.

- Make a successful transfer also add a transaction (this means lifting transactions state up too, and rethinking the fake fetch).

- Add a per-account filter to the transactions page.

- Extract the loading logic into a `useTransactions()` custom hook.

<details> <summary><strong>Stuck? Reveal solution</strong></summary>

`src/main.jsx`

``` jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import { Provider } from "./components/ui/provider";
import App from "./App.jsx";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <Provider>
      <BrowserRouter>
        <App />
      </BrowserRouter>
    </Provider>
  </StrictMode>
);
```

`src/api/fakeApi.js`

``` js
import { transactions } from "../data/transactions";

export function fetchTransactions({ shouldFail = false } = {}) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (shouldFail) {
        reject(new Error("Could not load transactions. Please try again."));
      } else {
        resolve(transactions);
      }
    }, 800);
  });
}
```

To test the error path, temporarily call `fetchTransactions({ shouldFail: true })` in the page.

`src/components/Header.jsx`

``` jsx
import { Box, Flex, Heading, HStack, Link } from "@chakra-ui/react";
import { NavLink } from "react-router-dom";

const navStyle = {
  "&[aria-current=page]": { fontWeight: "bold", textDecoration: "underline" },
};

export default function Header() {
  return (
    <Box as="header" bg="blue.600" color="white" py="4" px="6">
      <Flex maxW="6xl" mx="auto" justify="space-between" align="center">
        <Heading size="lg">Mini Bank</Heading>
        <HStack as="nav" gap="6">
          <Link asChild css={navStyle}>
            <NavLink to="/" end>Dashboard</NavLink>
          </Link>
          <Link asChild css={navStyle}>
            <NavLink to="/transactions">Transactions</NavLink>
          </Link>
          <Link asChild css={navStyle}>
            <NavLink to="/transfer">Transfer</NavLink>
          </Link>
        </HStack>
      </Flex>
    </Box>
  );
}
```

The `end` prop on the root link stops it from matching every route.

`src/pages/Dashboard.jsx`

``` jsx
import { Heading, SimpleGrid } from "@chakra-ui/react";
import AccountCard from "../components/AccountCard";

export default function Dashboard({ accounts }) {
  return (
    <>
      <Heading size="lg" mb="4">Your accounts</Heading>
      <SimpleGrid columns={{ base: 1, md: 3 }} gap="6">
        {accounts.map((a) => (
          <AccountCard key={a.id} account={a} />
        ))}
      </SimpleGrid>
    </>
  );
}
```

`src/pages/Transfer.jsx`

``` jsx
import { Heading } from "@chakra-ui/react";
import TransferForm from "../components/TransferForm";

export default function Transfer({ accounts, onTransfer }) {
  return (
    <>
      <Heading size="lg" mb="4">Transfer money</Heading>
      <TransferForm accounts={accounts} onTransfer={onTransfer} />
    </>
  );
}
```

`src/pages/Transactions.jsx`

``` jsx
import { useEffect, useState } from "react";
import { Alert, Heading, Spinner, Stack } from "@chakra-ui/react";
import TransactionsTable from "../components/TransactionsTable";
import { fetchTransactions } from "../api/fakeApi";

export default function Transactions() {
  const [transactions, setTransactions] = useState([]);
  const [status, setStatus] = useState("loading"); // "loading" | "success" | "error"
  const [errorMessage, setErrorMessage] = useState("");

  useEffect(() => {
    let ignore = false;
    setStatus("loading");

    fetchTransactions()
      .then((data) => {
        if (!ignore) {
          setTransactions(data);
          setStatus("success");
        }
      })
      .catch((err) => {
        if (!ignore) {
          setErrorMessage(err.message);
          setStatus("error");
        }
      });

    return () => {
      ignore = true;
    };
  }, []);

  return (
    <Stack gap="4">
      <Heading size="lg">Transactions</Heading>

      {status === "loading" && <Spinner size="lg" />}

      {status === "error" && (
        <Alert.Root status="error">
          <Alert.Indicator />
          <Alert.Title>{errorMessage}</Alert.Title>
        </Alert.Root>
      )}

      {status === "success" && <TransactionsTable transactions={transactions} />}
    </Stack>
  );
}
```

`src/components/TransactionsTable.jsx`: only two changes from Milestone 3. Delete the `import { transactions } ...` line and change the signature to `export default function TransactionsTable({ transactions })`.

`src/App.jsx`

``` jsx
import { useState } from "react";
import { Box, Container, Text } from "@chakra-ui/react";
import { Route, Routes } from "react-router-dom";
import Header from "./components/Header";
import Dashboard from "./pages/Dashboard";
import Transactions from "./pages/Transactions";
import Transfer from "./pages/Transfer";
import { accounts as initialAccounts } from "./data/accounts";
import { round2 } from "./utils/money";

export default function App() {
  const [accounts, setAccounts] = useState(initialAccounts);

  const handleTransfer = (fromId, toId, amount) => {
    setAccounts((prev) =>
      prev.map((a) => {
        if (a.id === fromId) {
          return { ...a, balance: round2(a.balance - amount) };
        }
        if (a.id === toId) {
          const delta = a.type === "credit" ? -amount : amount;
          return { ...a, balance: round2(a.balance + delta) };
        }
        return a;
      })
    );
  };

  return (
    <Box minH="100vh" bg="bg.muted">
      <Header />
      <Container maxW="6xl" py="8">
        <Routes>
          <Route path="/" element={<Dashboard accounts={accounts} />} />
          <Route path="/transactions" element={<Transactions />} />
          <Route
            path="/transfer"
            element={<Transfer accounts={accounts} onTransfer={handleTransfer} />}
          />
          <Route path="*" element={<Text>Page not found.</Text>} />
        </Routes>
      </Container>
    </Box>
  );
}
```

</details>

------------------------------------------------------------------------

## How the pieces map to real work

<div class="tableWrapper">

|                                             |                                                                                                                  |
|---------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| Pattern in this project                     | What it looks like in a production codebase                                                                      |
| `data/*.js` separate from components        | API response types, mock data for Storybook and tests                                                            |
| `getAvailable()` derived from stored fields | Computed fields and selectors; the server often sends both, but the UI should not trust a copy that can go stale |
| Branching on `account.type`                 | Discriminated unions (TypeScript), per-product card components                                                   |
| Lifting `accounts` to `App`                 | Shared state in a context, or a store like Zustand/Redux                                                         |
| Fake `fetchTransactions` + status state     | Data-fetching libraries (TanStack Query) replace the hand-written `useEffect`                                    |
| React Hook Form + `validate` rules          | Same, often paired with a schema library like Zod                                                                |
| `Routes` + shared layout                    | Nested routes, protected routes, route-level data loading                                                        |
| Rounding to 2 decimals                      | Money stored as integer minor units (cents)                                                                      |
| Credit card `balance` = amount owed         | Sign conventions are a classic source of bugs; document them once and stay consistent                            |

</div>

## Session checklist

Before ending any session, note where you stopped:

- Last milestone completed: \_\_\_\_

- What clicked: \_\_\_\_

- What is still fuzzy: \_\_\_\_

- Questions to paste to me next time: \_\_\_\_
