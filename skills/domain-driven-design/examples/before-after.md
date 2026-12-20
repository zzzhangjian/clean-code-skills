# Before / After

## Before

An anemic domain model where the `Order` class is a passive data container with no behavior, and all business logic is scattered across `OrderService`.

```java
// Anemic entity — just a data bag
public class Order {
    public Long id;
    public List<OrderLine> lines;
    public String status;
    public BigDecimal totalAmount;
    public String customerId;
}

// All logic lives in the service
public class OrderService {

    public void addItem(Order order, Product product, int quantity) {
        OrderLine line = new OrderLine();
        line.productId = product.id;
        line.quantity = quantity;
        line.unitPrice = product.price;
        order.lines.add(line);
        order.totalAmount = order.lines.stream()
            .map(l -> l.unitPrice.multiply(BigDecimal.valueOf(l.quantity)))
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    public void cancel(Order order) {
        if (!order.status.equals("PENDING") && !order.status.equals("CONFIRMED")) {
            throw new IllegalStateException("Cannot cancel");
        }
        order.status = "CANCELLED";
    }

    public void confirm(Order order) {
        if (order.lines == null || order.lines.isEmpty()) {
            throw new IllegalStateException("Cannot confirm empty order");
        }
        order.status = "CONFIRMED";
    }
}
```

## After

`Order` becomes a rich aggregate root that owns its invariants and exposes domain-language behavior; `OrderService` becomes a thin application-layer coordinator.

```java
// Rich aggregate root — enforces all invariants internally
public class Order {
    private final OrderId id;
    private final List<OrderLine> lines = new ArrayList<>();
    private OrderStatus status;
    private Money total;

    private Order(OrderId id, CustomerId customerId) {
        this.id = id;
        this.status = OrderStatus.PENDING;
        this.total = Money.ZERO;
    }

    public static Order place(OrderId id, CustomerId customerId) {
        return new Order(id, customerId);
    }

    public void addItem(Product product, int quantity) {
        Validate.isTrue(quantity > 0, "Quantity must be positive");
        Validate.isTrue(status == OrderStatus.PENDING, "Cannot modify a non-pending order");
        lines.add(OrderLine.of(product.getId(), product.getPrice(), quantity));
        recalculateTotal();
    }

    public void confirm() {
        if (lines.isEmpty()) {
            throw new DomainException("Cannot confirm an order with no items");
        }
        this.status = OrderStatus.CONFIRMED;
    }

    public void cancel() {
        if (!status.isCancellable()) {
            throw new DomainException("Order in status " + status + " cannot be cancelled");
        }
        this.status = OrderStatus.CANCELLED;
    }

    private void recalculateTotal() {
        this.total = lines.stream()
            .map(OrderLine::lineTotal)
            .reduce(Money.ZERO, Money::add);
    }

    // Getters return immutable views only
    public List<OrderLine> lines() { return Collections.unmodifiableList(lines); }
    public Money total()           { return total; }
    public OrderStatus status()    { return status; }
}

// Application service is thin — orchestrates, does not contain business rules
public class PlaceOrderUseCase {
    private final OrderRepository orderRepository;
    private final ProductRepository productRepository;

    public OrderId execute(PlaceOrderCommand cmd) {
        Order order = Order.place(OrderId.generate(), cmd.customerId());
        for (var item : cmd.requestedItems()) {
            Product product = productRepository.findById(item.productId())
                .orElseThrow(() -> new ProductNotFoundException(item.productId()));
            order.addItem(product, item.quantity());
        }
        order.confirm();
        orderRepository.save(order);
        return order.getId();
    }
}
```

Key improvements:
- Business rules (`confirm`, `cancel`, `addItem`) live inside `Order` — the anemic model anti-pattern is eliminated
- `Order.status.isCancellable()` encapsulates the cancellation-eligibility rule in an enum method rather than in a service
- External code cannot corrupt the aggregate: `lines` is returned as an unmodifiable view; `total` is always recalculated internally
- `OrderService` is renamed to `PlaceOrderUseCase` per the Ubiquitous Language (application command, not a generic "service")
- `Money` is a Value Object, preventing `double` arithmetic errors on financial amounts (Primitive Obsession eliminated)
