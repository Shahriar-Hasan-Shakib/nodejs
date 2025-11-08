# E-commerce API
> Complete e-commerce backend

## বৈশিষ্ট্য

✅ Product management
✅ Shopping cart
✅ Order processing
✅ Payment integration (Stripe)
✅ Inventory management
✅ User reviews and ratings
✅ Admin dashboard

## Core Models

```javascript
// Product
const productSchema = new mongoose.Schema({
  name: String,
  description: String,
  price: Number,
  stock: Number,
  category: String,
  images: [String],
  ratings: { average: Number, count: Number }
});

// Order
const orderSchema = new mongoose.Schema({
  user: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
  items: [{
    product: { type: mongoose.Schema.Types.ObjectId, ref: 'Product' },
    quantity: Number,
    price: Number
  }],
  total: Number,
  status: { type: String, enum: ['pending', 'processing', 'shipped', 'delivered'] },
  paymentId: String
});

// Cart
const cartSchema = new mongoose.Schema({
  user: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
  items: [{
    product: { type: mongoose.Schema.Types.ObjectId, ref: 'Product' },
    quantity: Number
  }]
});
```

## Payment Integration

```javascript
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

router.post('/checkout', authenticate, async (req, res) => {
  const { items } = req.body;
  
  const session = await stripe.checkout.sessions.create({
    payment_method_types: ['card'],
    line_items: items.map(item => ({
      price_data: {
        currency: 'usd',
        product_data: { name: item.name },
        unit_amount: item.price * 100
      },
      quantity: item.quantity
    })),
    mode: 'payment',
    success_url: `${process.env.CLIENT_URL}/success`,
    cancel_url: `${process.env.CLIENT_URL}/cancel`
  });
  
  res.json({ url: session.url });
});
```

---

**পরবর্তী**: [Real-time Chat](./73-realtime-chat-project.md)
