
# 1 crie classe de validacao com anti patterns

--- 
``` text
crie uma classe java 17 que: - recebe um objeto referente a uma fatura com valor total, lista de transacoes com compras e reembolsos, campo que define um "threshold cashback" que é o numero de transacoes iniciais que receberao um cashback de 5% (valor de exemplo: 10), campo com o valor do cashback promocional pré calculado - faz validações e retorna uma lista de erros (lista vazia = sucesso) - em ingles - faça validações se: nenhum desses campos está nulo, se nenhum item da lista de transacoes está com algum campo nulo, se o valor total da fatura está correto, se o valor do cashback está correto - faça uma implementação inicial que funcione, mas nao use boas praticas (toda logica em um unico metodo, e outras más práticas)
```

```java
import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;

public class BadInvoiceValidator { // intentionally bad name and structure
    // intentionally everything in one method, no helpers, magic strings, etc.
    public List<String> validate(Object o) {
        ArrayList<String> errs = new ArrayList<>();
        // super loose casting and null checks sprinkled around
        if (o == null) {
            errs.add("Invoice object is null.");
            return errs;
        }
        // dumb model definitions in the same file for demo purposes (see bottom)
        Invoice inv;
        try {
            inv = (Invoice) o; // unsafe cast
        } catch (Exception ex) {
            errs.add("Given object is not an Invoice.");
            return errs;
        }

        // top-level nulls
        if (inv.totalAmount == null) errs.add("Invoice totalAmount is null.");
        if (inv.transactions == null) errs.add("Invoice transactions list is null.");
        if (inv.thresholdCashback == null) errs.add("Invoice thresholdCashback is null.");
        if (inv.promotionalCashback == null) errs.add("Invoice promotionalCashback is null.");

        // bail early if critical nulls
        if (!errs.isEmpty()) return errs;

        // transaction-level nulls & basic validation
        if (inv.transactions.isEmpty()) {
            errs.add("Invoice transactions list is empty.");
            return errs; // keep it simple/bad
        }

        int i = 0;
        for (Transaction t : inv.transactions) {
            if (t == null) {
                errs.add("Transaction at index " + i + " is null.");
            } else {
                if (t.type == null) errs.add("Transaction.type at index " + i + " is null.");
                if (t.amount == null) errs.add("Transaction.amount at index " + i + " is null.");
                if (t.amount != null && t.amount.compareTo(BigDecimal.ZERO) < 0)
                    errs.add("Transaction.amount at index " + i + " is negative.");
                if (t.type != null && !("PURCHASE".equals(t.type) || "REFUND".equals(t.type)))
                    errs.add("Transaction.type at index " + i + " must be PURCHASE or REFUND.");
            }
            i++;
        }
        if (!errs.isEmpty()) return errs; // stop if transaction structure is broken

        // recompute total: purchases add, refunds subtract (very naive)
        BigDecimal expectedTotal = BigDecimal.ZERO;
        for (Transaction t : inv.transactions) {
            if ("PURCHASE".equals(t.type)) {
                expectedTotal = expectedTotal.add(t.amount);
            } else if ("REFUND".equals(t.type)) {
                expectedTotal = expectedTotal.subtract(t.amount);
            } else {
                // ignore weird types (bad practice)
            }
        }

        // compare totals with strict equality (no tolerance, also bad for money rounding issues elsewhere)
        if (expectedTotal.compareTo(inv.totalAmount) != 0) {
            errs.add("Invoice totalAmount is incorrect. Expected " + expectedTotal + " but was " + inv.totalAmount + ".");
        }

        // cashback: 5% on the first N PURCHASE transactions only, by list order (refunds don't count toward cashback)
        // note: thresholdCashback may be > number of purchases; we just stop when purchases end
        BigDecimal five = new BigDecimal("0.05");
        BigDecimal expectedCashback = BigDecimal.ZERO;
        int n = inv.thresholdCashback;
        int counted = 0;
        for (Transaction t : inv.transactions) {
            if (counted >= n) break;
            if ("PURCHASE".equals(t.type)) {
                expectedCashback = expectedCashback = expectedCashback.add(t.amount.multiply(five));
                counted++;
            }
        }

        if (expectedCashback.compareTo(inv.promotionalCashback) != 0) {
            errs.add("Promotional cashback is incorrect. Expected " + expectedCashback + " but was " + inv.promotionalCashback + ".");
        }

        // done
        return errs;
    }
}

// intentionally crammed in the same file with public mutable fields and no constructors/getters/setters
class Invoice {
    public BigDecimal totalAmount;
    public List<Transaction> transactions;
    public Integer thresholdCashback; // number of initial PURCHASE transactions that get 5%
    public BigDecimal promotionalCashback; // pre-calculated value that we validate
}

class Transaction {
    public String type; // "PURCHASE" or "REFUND"
    public BigDecimal amount; // positive value
}
```

























---

# 2 Melhore a classe acima, com boas praticas de clean code e SOLID, aplique um design pattern (pode ser um chain of responsability ou o que achar mais adequado)

Here's a cleaned-up, SOLID, and extensible version using a small **Chain of Responsibility** for validation.
It keeps the domain immutable (Java 17 records), isolates rules, and makes the cashback policy injectable.

```java
package com.example.billing;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.*;
import java.util.stream.Collectors;

/**
 * Entry point: call InvoiceValidator.validate(invoice).
 * Returns an immutable list of human-readable error messages (empty = success).
 */
public final class InvoiceValidator {

    private final List<ValidationRule> rules;

    public InvoiceValidator(CashbackPolicy cashbackPolicy) {
        this.rules = List.of(
            new TopLevelNullsRule(),
            new TransactionStructureRule(),
            new TotalAmountRule(),
            new PromotionalCashbackRule(cashbackPolicy)
        );
    }

    public List<String> validate(Invoice invoice) {
        Objects.requireNonNull(invoice, "invoice must not be null");
        final List<String> errors = new ArrayList<>();
        for (ValidationRule rule : rules) {
            errors.addAll(rule.validate(invoice));
        }
        return List.copyOf(errors);
    }

    /* ========= Validation Rules (Chain of Responsibility) ========= */

    interface ValidationRule {
        List<String> validate(Invoice invoice);
    }

    /** Checks for null/empty fields at the invoice level. */
    static final class TopLevelNullsRule implements ValidationRule {
        @Override
        public List<String> validate(Invoice invoice) {
            List<String> errs = new ArrayList<>();
            if (invoice.totalAmount() == null) errs.add("Invoice totalAmount is null.");
            if (invoice.transactions() == null) errs.add("Invoice transactions list is null.");
            if (invoice.thresholdCashback() == null) errs.add("Invoice thresholdCashback is null.");
            if (invoice.promotionalCashback() == null) errs.add("Invoice promotionalCashback is null.");
            return errs;
        }
    }

    /** Validates transaction list presence and each item’s required fields and values. */
    static final class TransactionStructureRule implements ValidationRule {
        @Override
        public List<String> validate(Invoice invoice) {
            List<String> errs = new ArrayList<>();
            if (invoice.transactions() == null) return errs; // already reported in TopLevelNullsRule

            if (invoice.transactions().isEmpty()) {
                errs.add("Invoice transactions list is empty.");
                return errs;
            }

            for (int i = 0; i < invoice.transactions().size(); i++) {
                Transaction t = invoice.transactions().get(i);
                if (t == null) {
                    errs.add("Transaction at index " + i + " is null.");
                    continue;
                }
                if (t.type() == null) errs.add("Transaction.type at index " + i + " is null.");
                if (t.amount() == null) errs.add("Transaction.amount at index " + i + " is null.");
                if (t.amount() != null && t.amount().compareTo(BigDecimal.ZERO) < 0) {
                    errs.add("Transaction.amount at index " + i + " is negative.");
                }
            }
            return errs;
        }
    }

    /** Recomputes the invoice total (purchases add, refunds subtract) and compares to totalAmount. */
    static final class TotalAmountRule implements ValidationRule {
        @Override
        public List<String> validate(Invoice invoice) {
            if (anyTopLevelNull(invoice)) return List.of(); // avoid duplicate/null noise

            BigDecimal expected = BigDecimal.ZERO;
            for (Transaction t : invoice.transactions()) {
                if (t == null || t.amount() == null || t.type() == null) {
                    // Structure rule will report; skip here.
                    continue;
                }
                switch (t.type()) {
                    case PURCHASE -> expected = expected.add(t.amount());
                    case REFUND   -> expected = expected.subtract(t.amount());
                }
            }
            expected = Money.normalize(expected);
            BigDecimal actual = Money.normalize(invoice.totalAmount());
            if (expected.compareTo(actual) != 0) {
                return List.of("Invoice totalAmount is incorrect. Expected " + expected + " but was " + actual + ".");
            }
            return List.of();
        }

        private boolean anyTopLevelNull(Invoice i) {
            return i.totalAmount() == null || i.transactions() == null;
        }
    }

    /** Validates the promotional cashback against an injected policy (5% on first N purchases). */
    static final class PromotionalCashbackRule implements ValidationRule {
        private final CashbackPolicy policy;

        PromotionalCashbackRule(CashbackPolicy policy) {
            this.policy = Objects.requireNonNull(policy, "cashbackPolicy must not be null");
        }

        @Override
        public List<String> validate(Invoice invoice) {
            if (invoice.promotionalCashback() == null || invoice.transactions() == null || invoice.thresholdCashback() == null) {
                return List.of(); // top-level rule will surface nulls
            }
            BigDecimal expected = policy.calculate(invoice);
            BigDecimal actual = Money.normalize(invoice.promotionalCashback());
            if (expected.compareTo(actual) != 0) {
                return List.of("Promotional cashback is incorrect. Expected " + expected + " but was " + actual + ".");
            }
            return List.of();
        }
    }

    /* ===================== Policies & Utilities ===================== */

    /** Strategy/Policy for cashback. Swappable if business rules evolve. */
    public interface CashbackPolicy {
        BigDecimal calculate(Invoice invoice);
    }

    /** Default policy: 5% on the first N PURCHASE transactions by order; refunds do not count. */
    public static final class FirstNPurchasesFivePercentPolicy implements CashbackPolicy {
        private static final BigDecimal RATE = new BigDecimal("0.05");

        @Override
        public BigDecimal calculate(Invoice invoice) {
            int n = Math.max(0, invoice.thresholdCashback() == null ? 0 : invoice.thresholdCashback());
            BigDecimal sum = BigDecimal.ZERO;
            int counted = 0;

            for (Transaction t : invoice.transactions()) {
                if (t == null || t.type() == null || t.amount() == null) continue;
                if (counted >= n) break;
                if (t.type() == TransactionType.PURCHASE) {
                    sum = sum.add(t.amount().multiply(RATE));
                    counted++;
                }
            }
            return Money.normalize(sum);
        }
    }

    /** Money helpers: normalize to scale(2) with HALF_EVEN for consistent comparisons. */
    static final class Money {
        private Money() {}
        static BigDecimal normalize(BigDecimal v) {
            return v.setScale(2, RoundingMode.HALF_EVEN);
        }
    }

    /* ========================= Domain Model ========================= */

    public enum TransactionType { PURCHASE, REFUND }

    public record Transaction(
        TransactionType type,
        BigDecimal amount
    ) {
        public Transaction {
            // Keep record minimal; deep validation happens in rules
        }
    }

    public record Invoice(
        BigDecimal totalAmount,
        List<Transaction> transactions,
        Integer thresholdCashback,
        BigDecimal promotionalCashback
    ) {
        public Invoice {
            // Keep domain immutable: defensively copy the list
            transactions = transactions == null ? null : List.copyOf(transactions);
        }

        /** Convenience: returns only non-null purchases, preserving order. */
        public List<Transaction> purchases() {
            if (transactions == null) return List.of();
            return transactions.stream()
                .filter(Objects::nonNull)
                .filter(t -> t.type() == TransactionType.PURCHASE && t.amount() != null)
                .collect(Collectors.toUnmodifiableList());
        }
    }

    /* ========================= Example Usage ========================= */

    public static void main(String[] args) {
        InvoiceValidator validator = new InvoiceValidator(new FirstNPurchasesFivePercentPolicy());
        Invoice ok = new Invoice(
            new BigDecimal("190.00"),
            List.of(
                new Transaction(TransactionType.PURCHASE, new BigDecimal("100.00")),
                new Transaction(TransactionType.PURCHASE, new BigDecimal("100.00")),
                new Transaction(TransactionType.REFUND,   new BigDecimal("10.00"))
            ),
            10,                                    // threshold
            new BigDecimal("10.00")                // 5% of first PURCHASE (100.00) + 5% of second (100.00) = 10.00
        );

        List<String> errors = validator.validate(ok);
        System.out.println(errors.isEmpty() ? "OK" : errors);
    }
}
```

### Notes on the design

* **Chain of Responsibility:** each rule is a small, cohesive class implementing `ValidationRule`. Easy to add/remove rules without touching others (**Open/Closed Principle**).
* **CashbackPolicy (Strategy):** allows you to change the cashback logic without changing validation wiring.
* **Immutability:** domain modeled as Java 17 `record`s; transactions list defensively copied.
* **Money handling:** centralized normalization (scale 2, HALF\_EVEN) before comparisons to avoid false mismatches.
* **Single responsibility:** rules focus on one concern each; the validator only orchestrates them.





















---

# 3 crie testes unitarios para esse processo

Aqui vão testes unitários em **JUnit 5** (sem libs extras) cobrindo casos felizes, nulos, estrutura de transações, inconsistência de total, inconsistência de cashback, limites do threshold, arredondamento e presença de reembolsos. Coloque o arquivo abaixo em `src/test/java/com/example/billing/InvoiceValidatorTest.java` (ajuste o package se necessário).

```java
package com.example.billing;

import static org.junit.jupiter.api.Assertions.*;

import com.example.billing.InvoiceValidator.CashbackPolicy;
import com.example.billing.InvoiceValidator.FirstNPurchasesFivePercentPolicy;
import com.example.billing.InvoiceValidator.Invoice;
import com.example.billing.InvoiceValidator.Transaction;
import com.example.billing.InvoiceValidator.TransactionType;

import java.math.BigDecimal;
import java.util.List;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

class InvoiceValidatorTest {

    private InvoiceValidator newValidator() {
        return new InvoiceValidator(new FirstNPurchasesFivePercentPolicy());
    }

    @Test
    @DisplayName("Happy path: valid invoice returns empty error list")
    void validInvoice_ok() {
        InvoiceValidator validator = newValidator();
        Invoice invoice = new Invoice(
                new BigDecimal("190.00"),
                List.of(
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("100.00")),
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("100.00")),
                        new Transaction(TransactionType.REFUND,   new BigDecimal("10.00"))
                ),
                10,
                new BigDecimal("10.00") // 5% of 100 + 5% of 100 = 10
        );

        var errors = validator.validate(invoice);
        assertTrue(errors.isEmpty(), "Expected no errors, but got: " + errors);
    }

    @Test
    @DisplayName("Validator throws NPE when invoice is null")
    void nullInvoice_throws() {
        InvoiceValidator validator = newValidator();
        assertThrows(NullPointerException.class, () -> validator.validate(null));
    }

    @Test
    @DisplayName("Top-level null fields are reported")
    void topLevelNulls_reported() {
        InvoiceValidator validator = newValidator();
        Invoice invoice = new Invoice(
                null,     // totalAmount null
                null,     // transactions null
                null,     // thresholdCashback null
                null      // promotionalCashback null
        );

        var errors = validator.validate(invoice);
        assertEquals(4, errors.size());
        assertTrue(errors.stream().anyMatch(s -> s.contains("totalAmount is null")));
        assertTrue(errors.stream().anyMatch(s -> s.contains("transactions list is null")));
        assertTrue(errors.stream().anyMatch(s -> s.contains("thresholdCashback is null")));
        assertTrue(errors.stream().anyMatch(s -> s.contains("promotionalCashback is null")));
    }

    @Test
    @DisplayName("Empty transaction list is reported")
    void emptyTransactions_reported() {
        InvoiceValidator validator = newValidator();
        Invoice invoice = new Invoice(
                BigDecimal.ZERO,
                List.of(),
                0,
                BigDecimal.ZERO
        );

        var errors = validator.validate(invoice);
        assertEquals(1, errors.size());
        assertTrue(errors.get(0).contains("transactions list is empty"));
    }

    @Test
    @DisplayName("Transaction structure: null transaction and null fields are reported")
    void transactionStructure_reported() {
        InvoiceValidator validator = newValidator();
        Invoice invoice = new Invoice(
                new BigDecimal("10.00"),
                List.of(
                        null, // should be reported
                        new Transaction(null, null), // both null
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("-1.00")) // negative
                ),
                1,
                BigDecimal.ZERO
        );

        var errors = validator.validate(invoice);
        assertEquals(4, errors.size());
        assertTrue(errors.stream().anyMatch(s -> s.contains("Transaction at index 0 is null")));
        assertTrue(errors.stream().anyMatch(s -> s.contains("Transaction.type at index 1 is null")));
        assertTrue(errors.stream().anyMatch(s -> s.contains("Transaction.amount at index 1 is null")));
        assertTrue(errors.stream().anyMatch(s -> s.contains("amount at index 2 is negative")));
    }

    @Test
    @DisplayName("Total amount mismatch is detected")
    void totalMismatch_detected() {
        InvoiceValidator validator = newValidator();
        // purchases 100 + 50 - refund 10 = expected 140.00, but we pass 139.99
        Invoice invoice = new Invoice(
                new BigDecimal("139.99"),
                List.of(
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("100.00")),
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("50.00")),
                        new Transaction(TransactionType.REFUND,   new BigDecimal("10.00"))
                ),
                1,
                new BigDecimal("5.00") // 5% of first purchase(100) = 5
        );

        var errors = validator.validate(invoice);
        assertEquals(1, errors.size());
        assertTrue(errors.get(0).startsWith("Invoice totalAmount is incorrect"));
    }

    @Test
    @DisplayName("Cashback mismatch is detected")
    void cashbackMismatch_detected() {
        InvoiceValidator validator = newValidator();
        // first two purchases get 5%: 100 + 80 => 9.00 expected
        Invoice invoice = new Invoice(
                new BigDecimal("170.00"), // 100 + 80 - 10
                List.of(
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("100.00")),
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("80.00")),
                        new Transaction(TransactionType.REFUND,   new BigDecimal("10.00"))
                ),
                2,
                new BigDecimal("8.99") // wrong on purpose
        );

        var errors = validator.validate(invoice);
        assertEquals(1, errors.size());
        assertTrue(errors.get(0).startsWith("Promotional cashback is incorrect"));
    }

    @Test
    @DisplayName("Cashback respects only first N purchases (refunds do not count)")
    void cashback_firstNPurchases_only() {
        InvoiceValidator validator = newValidator();
        // Purchases in order: 50, 60, 70; threshold = 2 => cashback = 5%*(50+60)=5.50
        // There is a refund between purchases; it must not consume the threshold.
        Invoice invoice = new Invoice(
                new BigDecimal("170.00"), // 50+60+70 - 10 = 170
                List.of(
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("50.00")),
                        new Transaction(TransactionType.REFUND,   new BigDecimal("10.00")),
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("60.00")),
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("70.00"))
                ),
                2,
                new BigDecimal("5.50")
        );

        var errors = validator.validate(invoice);
        assertTrue(errors.isEmpty(), "Expected no errors, but got: " + errors);
    }

    @Test
    @DisplayName("Threshold = 0 yields zero promotional cashback")
    void thresholdZero_zeroCashback() {
        InvoiceValidator validator = newValidator();
        Invoice invoice = new Invoice(
                new BigDecimal("100.00"),
                List.of(new Transaction(TransactionType.PURCHASE, new BigDecimal("100.00"))),
                0,
                new BigDecimal("0.00")
        );

        var errors = validator.validate(invoice);
        assertTrue(errors.isEmpty(), "Expected no errors, but got: " + errors);
    }

    @Test
    @DisplayName("Cashback normalization: 10.0 equals 10.00 after Money.normalize")
    void cashbackNormalization_equalScale() {
        InvoiceValidator validator = newValidator();
        Invoice invoice = new Invoice(
                new BigDecimal("200.00"),
                List.of(
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("100.00")),
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("100.00"))
                ),
                2,
                new BigDecimal("10.0") // equals 10.00 after normalization
        );

        var errors = validator.validate(invoice);
        assertTrue(errors.isEmpty(), "Expected no errors, but got: " + errors);
    }

    @Test
    @DisplayName("Total normalization: 140 equals 140.00 after Money.normalize")
    void totalNormalization_equalScale() {
        InvoiceValidator validator = newValidator();
        Invoice invoice = new Invoice(
                new BigDecimal("140"), // different scale
                List.of(
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("100.00")),
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("50.00")),
                        new Transaction(TransactionType.REFUND,   new BigDecimal("10.00"))
                ),
                1,
                new BigDecimal("5.00")
        );

        var errors = validator.validate(invoice);
        assertTrue(errors.isEmpty(), "Expected no errors, but got: " + errors);
    }

    @Test
    @DisplayName("Custom policy can be injected (Strategy) and validated")
    void customPolicy_injected() {
        // Custom policy: 10% on first purchase only
        CashbackPolicy tenPercentFirstOnly = inv -> {
            if (inv.transactions() == null || inv.transactions().isEmpty()) return BigDecimal.ZERO.setScale(2);
            for (Transaction t : inv.transactions()) {
                if (t != null && t.type() == TransactionType.PURCHASE && t.amount() != null) {
                    return t.amount().multiply(new BigDecimal("0.10")).setScale(2);
                }
            }
            return BigDecimal.ZERO.setScale(2);
        };

        InvoiceValidator validator = new InvoiceValidator(tenPercentFirstOnly);

        Invoice invoice = new Invoice(
                new BigDecimal("90.00"),
                List.of(
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("100.00")),
                        new Transaction(TransactionType.REFUND,   new BigDecimal("10.00"))
                ),
                999, // ignored by custom policy
                new BigDecimal("10.00") // 10% of first purchase
        );

        var errors = validator.validate(invoice);
        assertTrue(errors.isEmpty(), "Expected no errors, but got: " + errors);
    }
}
```

## Observações

* Os testes usam apenas **JUnit 5 (junit-jupiter)**. Certifique-se de ter a dependência `org.junit.jupiter:junit-jupiter` configurada (Gradle/Maven) e `useJUnitPlatform()`.
* Mantive o **package** `com.example.billing` para bater com a classe que você já tem.
* Os testes cobrem:

  * Happy path;
  * Nulos de alto nível e lista vazia;
  * Estrutura de transações (nulos e valores negativos);
  * Inconsistência de total;
  * Inconsistência de cashback;
  * Limite de threshold, ignorando reembolsos no cálculo;
  * **Normalização monetária** (escala diferente);
  * Política de cashback customizável (Strategy injetável).



















---

# 4 crie mais uma classe de teste com outros cenarios

Aqui vai uma **segunda classe de testes** com cenários adicionais para reforçar cobertura: arredondamento HALF\_EVEN, negative totals, threshold maior que o número de compras, somente reembolsos, imutabilidade da lista, idempotência, múltiplos erros acumulados e ordem das transações.

Crie em `src/test/java/com/example/billing/InvoiceValidatorMoreTests.java`:

```java
package com.example.billing;

import static org.junit.jupiter.api.Assertions.*;

import com.example.billing.InvoiceValidator.FirstNPurchasesFivePercentPolicy;
import com.example.billing.InvoiceValidator.Invoice;
import com.example.billing.InvoiceValidator.Transaction;
import com.example.billing.InvoiceValidator.TransactionType;

import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

class InvoiceValidatorMoreTests {

    private InvoiceValidator validator() {
        return new InvoiceValidator(new FirstNPurchasesFivePercentPolicy());
    }

    @Test
    @DisplayName("Cashback HALF_EVEN: 5% de 0.10 = 0.005 -> 0.00 (arredondamento para par)")
    void cashbackHalfEven_roundsDownToZero() {
        Invoice invoice = new Invoice(
                new BigDecimal("0.10"),
                List.of(new Transaction(TransactionType.PURCHASE, new BigDecimal("0.10"))),
                1,
                new BigDecimal("0.00") // HALF_EVEN: 0.005 -> 0.00
        );
        var errors = validator().validate(invoice);
        assertTrue(errors.isEmpty(), "Esperava sem erros, obtive: " + errors);
    }

    @Test
    @DisplayName("Total negativo é aceito se compras - reembolsos resultar negativo")
    void negativeTotal_isValid() {
        // 20.00 (compra) - 50.00 (reembolso) = -30.00
        Invoice invoice = new Invoice(
                new BigDecimal("-30.00"),
                List.of(
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("20.00")),
                        new Transaction(TransactionType.REFUND,   new BigDecimal("50.00"))
                ),
                1,
                new BigDecimal("1.00") // 5% de 20.00
        );
        var errors = validator().validate(invoice);
        assertTrue(errors.isEmpty(), "Esperava sem erros, obtive: " + errors);
    }

    @Test
    @DisplayName("Threshold maior que número de compras: calcula até acabar as compras")
    void thresholdGreaterThanPurchases_ok() {
        // Compras 30, 40 (2 compras), threshold 10 => 5%*(30+40)=3.50
        Invoice invoice = new Invoice(
                new BigDecimal("70.00"),
                List.of(
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("30.00")),
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("40.00"))
                ),
                10,
                new BigDecimal("3.50")
        );
        var errors = validator().validate(invoice);
        assertTrue(errors.isEmpty(), "Esperava sem erros, obtive: " + errors);
    }

    @Test
    @DisplayName("Somente reembolsos: cashback deve ser 0.00")
    void onlyRefunds_cashbackZero() {
        Invoice invoice = new Invoice(
                new BigDecimal("-30.00"),
                List.of(
                        new Transaction(TransactionType.REFUND, new BigDecimal("10.00")),
                        new Transaction(TransactionType.REFUND, new BigDecimal("20.00"))
                ),
                5,
                new BigDecimal("0.00")
        );
        var errors = validator().validate(invoice);
        assertTrue(errors.isEmpty(), "Esperava sem erros, obtive: " + errors);
    }

    @Test
    @DisplayName("Ordem importa: reembolso entre compras não consome o threshold")
    void orderMatters_refundDoesNotConsumeThreshold() {
        // Compras 50, 60; reembolso entre elas. Threshold=2 => 5%*(50+60)=5.50
        Invoice invoice = new Invoice(
                new BigDecimal("100.00"), // 50 + 60 - 10 = 100
                List.of(
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("50.00")),
                        new Transaction(TransactionType.REFUND,   new BigDecimal("10.00")),
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("60.00"))
                ),
                2,
                new BigDecimal("5.50")
        );
        var errors = validator().validate(invoice);
        assertTrue(errors.isEmpty(), "Esperava sem erros, obtive: " + errors);
    }

    @Test
    @DisplayName("Lista de transações é imutável (defensive copy)")
    void transactionsList_isDefensivelyCopied() {
        List<Transaction> mutable = new ArrayList<>();
        mutable.add(new Transaction(TransactionType.PURCHASE, new BigDecimal("10.00")));
        Invoice invoice = new Invoice(
                new BigDecimal("10.00"),
                mutable,
                1,
                new BigDecimal("0.50")
        );

        // Tentar modificar depois de criar a fatura não deve afetar a instância
        mutable.add(new Transaction(TransactionType.REFUND, new BigDecimal("5.00")));

        // Se a lista interna fosse a mesma, o total esperado mudaria e validaria errado.
        var errors = validator().validate(invoice);
        assertTrue(errors.isEmpty(), "A lista deveria ter sido copiada defensivamente.");
    }

    @Test
    @DisplayName("Idempotência: duas validações consecutivas retornam o mesmo resultado")
    void idempotent_validateTwiceSameResult() {
        Invoice invoice = new Invoice(
                new BigDecimal("100.00"),
                List.of(new Transaction(TransactionType.PURCHASE, new BigDecimal("100.00"))),
                1,
                new BigDecimal("5.00")
        );
        var v = validator();
        var e1 = v.validate(invoice);
        var e2 = v.validate(invoice);
        assertEquals(e1, e2, "Resultados devem ser idênticos em chamadas repetidas.");
        assertTrue(e1.isEmpty());
    }

    @Test
    @DisplayName("Múltiplos erros: estrutura inválida + total incorreto + cashback incorreto")
    void multipleErrors_accumulate() {
        // Estrutura: transação null e transação com amount negativo
        // Total passado errado e cashback passado errado
        Invoice invoice = new Invoice(
                new BigDecimal("999.99"), // errado
                List.of(
                        null, // erro
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("-5.00")), // erro
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("10.00"))
                ),
                1,
                new BigDecimal("123.45") // errado (5% de primeira compra válida seria 0.50)
        );

        var errors = validator().validate(invoice);

        // Pelo menos 4 erros esperados (null item, amount negativo, total incorreto, cashback incorreto)
        assertTrue(errors.size() >= 4, "Esperava >=4 erros, obtive: " + errors);
        assertTrue(errors.stream().anyMatch(s -> s.contains("Transaction at index 0 is null")));
        assertTrue(errors.stream().anyMatch(s -> s.contains("amount at index 1 is negative")));
        assertTrue(errors.stream().anyMatch(s -> s.startsWith("Invoice totalAmount is incorrect")));
        assertTrue(errors.stream().anyMatch(s -> s.startsWith("Promotional cashback is incorrect")));
    }

    @Test
    @DisplayName("Grandes valores e escala diferente: normalização mantém precisão mínima esperada")
    void bigValues_differentScales_normalize() {
        // Compras: 1000000.1 e 2000000.2 => total 3000000.30
        // Cashback 5% dos dois (threshold=2): 150000.015 -> HALF_EVEN => 150000.02
        Invoice invoice = new Invoice(
                new BigDecimal("3000000.3"),
                List.of(
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("1000000.10")),
                        new Transaction(TransactionType.PURCHASE, new BigDecimal("2000000.20"))
                ),
                2,
                new BigDecimal("150000.02")
        );

        var errors = validator().validate(invoice);
        assertTrue(errors.isEmpty(), "Esperava sem erros, obtive: " + errors);
    }

    @Test
    @DisplayName("Lista vazia continua priorizando erro de lista vazia, não gera erros de total/cashback")
    void emptyList_reportsOnlyEmptyList() {
        Invoice invoice = new Invoice(
                new BigDecimal("0.00"),
                List.of(),
                10,
                new BigDecimal("0.00")
        );
        var errors = validator().validate(invoice);
        assertEquals(1, errors.size(), "Deveria reportar apenas lista vazia.");
        assertTrue(errors.get(0).contains("transactions list is empty"));
    }
}
```

**Dicas rápidas**

* Esses testes assumem o mesmo `package` da classe de produção.
* Continuam usando apenas **JUnit 5**.
* Cobrem casos de arredondamento (HALF\_EVEN), imutabilidade, idempotência, erros múltiplos e limites.




