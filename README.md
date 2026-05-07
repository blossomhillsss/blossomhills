import {
  useEffect,
  useMemo,
  useState,
  type CSSProperties,
  type FormEvent,
  type ReactNode,
} from "react";
import { AnimatePresence, motion, useScroll, useTransform } from "framer-motion";
import {
  ArrowRight,
  AudioLines,
  Bookmark,
  Bot,
  CalendarDays,
  Check,
  ChefHat,
  ChevronDown,
  ChevronLeft,
  ChevronRight,
  Clock3,
  Compass,
  Flame,
  Gauge,
  Heart,
  Home,
  LayoutGrid,
  MessageSquareText,
  Mic,
  MoonStar,
  Package,
  PlayCircle,
  Plus,
  Salad,
  ScrollText,
  Search,
  Settings2,
  ShoppingCart,
  Soup,
  Sparkles,
  Star,
  SunMedium,
  TimerReset,
  Users,
  UtensilsCrossed,
  Video,
  WandSparkles,
  X,
} from "lucide-react";
import { cn } from "./utils/cn";

type Page = "home" | "discover" | "recipe" | "cooking" | "community" | "dashboard";
type Difficulty = "Easy" | "Medium" | "Advanced";
type SpiceLevel = "Mild" | "Medium" | "Hot";
type BudgetTier = "Budget" | "Balanced" | "Premium";

interface Ingredient {
  item: string;
  qty: number;
  unit: string;
  optional?: boolean;
}

interface RecipeStep {
  title: string;
  detail: string;
  minutes: number;
}

interface Review {
  name: string;
  role: string;
  rating: number;
  comment: string;
}

interface Recipe {
  id: string;
  title: string;
  tagline: string;
  description: string;
  image: string;
  cuisine: string;
  difficulty: Difficulty;
  time: number;
  calories: number;
  rating: number;
  reviewsCount: number;
  servings: number;
  trending: number;
  spice: SpiceLevel;
  budget: BudgetTier;
  family: boolean;
  diets: string[];
  ingredients: Ingredient[];
  steps: RecipeStep[];
  chefTips: string[];
  pairings: string[];
  sides: string[];
  drinkPairing: string;
  dessertPairing: string;
  substitutions: Record<string, string>;
  nutrition: {
    protein: number;
    carbs: number;
    fat: number;
  };
  reviews: Review[];
  tutorialVideo: string;
}

interface RankedRecipe {
  recipe: Recipe;
  matched: string[];
  missing: string[];
  match: number;
  substitutes: string[];
}

interface GeneratedRecipe {
  title: string;
  cuisine: string;
  description: string;
  flavorProfile: string[];
  steps: string[];
  substitutions: string[];
  plating: string;
  tips: string[];
  nutrition: {
    protein: number;
    carbs: number;
    fat: number;
    calories: number;
  };
}

interface CommunityPost {
  id: number;
  name: string;
  role: string;
  handle: string;
  image: string;
  caption: string;
  likes: number;
  comments: number;
  followers: string;
  liked?: boolean;
}

interface ChatMessage {
  role: "assistant" | "user";
  text: string;
}

const tutorialVideo =
  "https://videos.pexels.com/video-files/6222566/6222566-uhd_3840_2160_24fps.mp4";

const heroFrames = [
  "/images/hero-ricette.png",
  "/images/recipe-chicken.png",
  "/images/recipe-risotto.png",
  "/images/recipe-dessert.png",
  "/images/recipe-ramen.png",
];

const recipes: Recipe[] = [
  {
    id: "tuscan-chicken-risotto",
    title: "Tuscan Garlic Chicken Risotto",
    tagline: "Creamy, comforting, and engineered for pantry wins.",
    description:
      "A deeply savory chicken and arborio rice risotto finished with parmesan, roasted garlic butter, and lemon herbs for a luxurious weeknight centerpiece.",
    image: "/images/recipe-chicken.png",
    cuisine: "Italian",
    difficulty: "Medium",
    time: 35,
    calories: 620,
    rating: 4.9,
    reviewsCount: 1284,
    servings: 2,
    trending: 96,
    spice: "Mild",
    budget: "Balanced",
    family: true,
    diets: ["halal", "high-protein", "family meal"],
    ingredients: [
      { item: "chicken thighs", qty: 2, unit: "pcs" },
      { item: "arborio rice", qty: 1, unit: "cup" },
      { item: "eggs", qty: 2, unit: "pcs", optional: true },
      { item: "parmesan cheese", qty: 0.5, unit: "cup" },
      { item: "garlic", qty: 4, unit: "cloves" },
      { item: "olive oil", qty: 2, unit: "tbsp" },
      { item: "chicken stock", qty: 3, unit: "cups" },
      { item: "butter", qty: 1, unit: "tbsp" },
      { item: "lemon zest", qty: 1, unit: "tsp", optional: true },
    ],
    steps: [
      {
        title: "Sear the chicken",
        detail:
          "Season and sear chicken until golden. Rest it while the fond develops in the pan for extra depth.",
        minutes: 7,
      },
      {
        title: "Toast the rice",
        detail:
          "Bloom garlic in olive oil, then toast arborio rice for a nutty base and glossy texture.",
        minutes: 4,
      },
      {
        title: "Ladle and stir",
        detail:
          "Add warm stock gradually, stirring until the rice turns creamy and just al dente.",
        minutes: 14,
      },
      {
        title: "Finish with richness",
        detail:
          "Fold in parmesan, butter, sliced chicken, and optional egg yolk ribbons for silkiness.",
        minutes: 5,
      },
      {
        title: "Plate and brighten",
        detail:
          "Top with lemon zest, cracked pepper, and a drizzle of herb oil before serving.",
        minutes: 2,
      },
    ],
    chefTips: [
      "Warm stock keeps the rice releasing starch steadily and prevents a gummy finish.",
      "If you have eggs on hand, whisk a yolk into the final spoonful for extra gloss.",
      "Swap parmesan with pecorino for a sharper finish if you want more intensity.",
    ],
    pairings: ["roasted cherry tomatoes", "sage butter", "charred lemon", "black pepper honey"],
    sides: ["shaved fennel salad", "crispy rosemary focaccia", "grilled broccolini"],
    drinkPairing: "Sparkling citrus basil spritz",
    dessertPairing: "Mini tiramisu cups",
    substitutions: {
      "parmesan cheese": "pecorino or nutritional yeast",
      butter: "olive oil",
      "chicken thighs": "turkey cutlets or oyster mushrooms",
      "chicken stock": "vegetable stock",
    },
    nutrition: {
      protein: 38,
      carbs: 48,
      fat: 26,
    },
    reviews: [
      {
        name: "Luca B.",
        role: "Home cook",
        rating: 5,
        comment: "The compatibility suggestions were uncanny. I only missed stock and Ricette filled the gaps beautifully.",
      },
      {
        name: "Amira S.",
        role: "Meal planner",
        rating: 5,
        comment: "Cooking mode kept my hands-free workflow perfect while juggling sides and dessert.",
      },
    ],
    tutorialVideo,
  },
  {
    id: "truffle-bucatini-burrata",
    title: "Truffle Tomato Burrata Bucatini",
    tagline: "Luxury pasta energy with minimal effort.",
    description:
      "Silky bucatini wrapped in slow-roasted tomato sauce, finished with burrata, basil, and a whisper of truffle for elegant dinner-party drama.",
    image: "/images/hero-ricette.png",
    cuisine: "Italian",
    difficulty: "Easy",
    time: 28,
    calories: 540,
    rating: 4.8,
    reviewsCount: 982,
    servings: 2,
    trending: 94,
    spice: "Mild",
    budget: "Premium",
    family: false,
    diets: ["vegetarian"],
    ingredients: [
      { item: "bucatini pasta", qty: 220, unit: "g" },
      { item: "tomatoes", qty: 5, unit: "pcs" },
      { item: "burrata cheese", qty: 1, unit: "ball" },
      { item: "garlic", qty: 3, unit: "cloves" },
      { item: "basil", qty: 12, unit: "leaves" },
      { item: "olive oil", qty: 2, unit: "tbsp" },
      { item: "truffle paste", qty: 1, unit: "tsp", optional: true },
    ],
    steps: [
      {
        title: "Build the sauce",
        detail: "Roast or blister tomatoes with garlic and olive oil until jammy and aromatic.",
        minutes: 10,
      },
      {
        title: "Boil the pasta",
        detail: "Cook bucatini to a springy al dente so it finishes beautifully in sauce.",
        minutes: 9,
      },
      {
        title: "Gloss and fold",
        detail: "Emulsify pasta water into the tomato base for a restaurant-style sheen.",
        minutes: 5,
      },
      {
        title: "Crown the bowl",
        detail: "Finish with burrata, basil, and optional truffle for a refined final flourish.",
        minutes: 2,
      },
    ],
    chefTips: [
      "A little truffle goes a long way; balance it with acidity from the tomatoes.",
      "Add burrata off-heat so it stays luscious instead of splitting.",
      "Reserve extra pasta water for the glossy finish.",
    ],
    pairings: ["calabrian chili", "aged balsamic", "charred sourdough"],
    sides: ["little gem Caesar", "marinated olives", "whipped ricotta toast"],
    drinkPairing: "Cucumber prosecco tonic",
    dessertPairing: "Citrus panna cotta",
    substitutions: {
      "burrata cheese": "fresh mozzarella or whipped ricotta",
      "truffle paste": "mushroom butter",
      basil: "flat leaf parsley",
    },
    nutrition: {
      protein: 18,
      carbs: 62,
      fat: 22,
    },
    reviews: [
      {
        name: "Elena R.",
        role: "Food stylist",
        rating: 5,
        comment: "This looks like a menu hero shot every time. The plating suggestions are outstanding.",
      },
      {
        name: "Daniel P.",
        role: "Creative director",
        rating: 4,
        comment: "Premium feel, effortless execution, and the sauce texture note is spot on.",
      },
    ],
    tutorialVideo,
  },
  {
    id: "seoul-rice-bowl",
    title: "Seoul Fire Rice Bowl",
    tagline: "Spicy, glossy, protein-rich comfort in one bowl.",
    description:
      "A gochujang-glazed chicken and egg rice bowl layered with sesame greens, quick pickles, and crunchy shallots.",
    image: "/images/recipe-ramen.png",
    cuisine: "Korean",
    difficulty: "Medium",
    time: 24,
    calories: 590,
    rating: 4.7,
    reviewsCount: 763,
    servings: 2,
    trending: 91,
    spice: "Hot",
    budget: "Balanced",
    family: true,
    diets: ["high-protein", "dairy-free"],
    ingredients: [
      { item: "chicken breast", qty: 1, unit: "pc" },
      { item: "rice", qty: 1.5, unit: "cups" },
      { item: "eggs", qty: 2, unit: "pcs" },
      { item: "gochujang", qty: 1, unit: "tbsp" },
      { item: "soy sauce", qty: 2, unit: "tbsp" },
      { item: "sesame oil", qty: 1, unit: "tbsp" },
      { item: "cucumber", qty: 1, unit: "pc" },
      { item: "scallions", qty: 2, unit: "stalks" },
    ],
    steps: [
      {
        title: "Marinate the chicken",
        detail: "Coat chicken with gochujang, soy, and sesame oil for sweet heat and caramelized edges.",
        minutes: 5,
      },
      {
        title: "Cook the rice",
        detail: "Steam rice until fluffy, then season lightly with sesame and salt.",
        minutes: 12,
      },
      {
        title: "Sear and glaze",
        detail: "Pan-sear the chicken until lacquered, then slice thinly for easy bowl layering.",
        minutes: 6,
      },
      {
        title: "Assemble with texture",
        detail: "Add jammy eggs, cucumber ribbons, scallions, and any crispy garnish you love.",
        minutes: 3,
      },
    ],
    chefTips: [
      "Balance spice with a touch of honey or pear puree if your pantry runs hot.",
      "Cold leftover rice works beautifully for a faster bowl.",
      "A fried egg increases the richness without more sauce.",
    ],
    pairings: ["kimchi slaw", "sesame spinach", "nori dust"],
    sides: ["cucumber salad", "miso soup", "crispy dumplings"],
    drinkPairing: "Yuzu iced tea",
    dessertPairing: "Black sesame gelato",
    substitutions: {
      gochujang: "sriracha plus a touch of miso",
      "chicken breast": "tofu or turkey strips",
      cucumber: "radish ribbons",
    },
    nutrition: {
      protein: 34,
      carbs: 54,
      fat: 21,
    },
    reviews: [
      {
        name: "Nadia K.",
        role: "Fitness coach",
        rating: 5,
        comment: "High-protein, satisfying, and the side suggestions made the bowl feel complete.",
      },
      {
        name: "Max L.",
        role: "Product engineer",
        rating: 4,
        comment: "The spice filter and AI pairings feel like a real premium product feature.",
      },
    ],
    tutorialVideo,
  },
  {
    id: "kyoto-miso-udon",
    title: "Kyoto Miso Mushroom Udon",
    tagline: "Earthy comfort with silky umami depth.",
    description:
      "A soothing miso broth with mushrooms, udon noodles, greens, and a glossy sesame finish designed for elegant comfort cooking.",
    image: "/images/recipe-risotto.png",
    cuisine: "Japanese",
    difficulty: "Easy",
    time: 22,
    calories: 470,
    rating: 4.8,
    reviewsCount: 641,
    servings: 2,
    trending: 89,
    spice: "Mild",
    budget: "Budget",
    family: true,
    diets: ["vegetarian", "vegan", "dairy-free"],
    ingredients: [
      { item: "udon noodles", qty: 2, unit: "packs" },
      { item: "miso paste", qty: 2, unit: "tbsp" },
      { item: "mushrooms", qty: 250, unit: "g" },
      { item: "bok choy", qty: 2, unit: "heads" },
      { item: "garlic", qty: 2, unit: "cloves" },
      { item: "ginger", qty: 1, unit: "tbsp" },
      { item: "soy sauce", qty: 1, unit: "tbsp" },
      { item: "sesame oil", qty: 1, unit: "tbsp" },
    ],
    steps: [
      {
        title: "Build the broth",
        detail: "Whisk miso into hot stock with garlic, ginger, and soy for a layered savory base.",
        minutes: 6,
      },
      {
        title: "Sear the mushrooms",
        detail: "Color mushrooms deeply before adding them to the broth for a more premium finish.",
        minutes: 5,
      },
      {
        title: "Cook the udon",
        detail: "Slip the noodles and bok choy into the broth until perfectly tender.",
        minutes: 7,
      },
      {
        title: "Finish with sesame",
        detail: "A final drizzle of sesame oil and scallions adds shine and aroma.",
        minutes: 2,
      },
    ],
    chefTips: [
      "Never boil miso aggressively or it will lose some nuance.",
      "Use mixed mushrooms for more layered umami.",
      "A soft egg can be added if you want extra richness.",
    ],
    pairings: ["toasted sesame", "nori flakes", "chili crisp"],
    sides: ["edamame", "seaweed salad", "ginger cucumbers"],
    drinkPairing: "Jasmine green tea",
    dessertPairing: "Mochi bites",
    substitutions: {
      "udon noodles": "ramen noodles or soba",
      "bok choy": "spinach or kale",
      mushrooms: "tofu and zucchini",
    },
    nutrition: {
      protein: 16,
      carbs: 58,
      fat: 17,
    },
    reviews: [
      {
        name: "Mina T.",
        role: "UX designer",
        rating: 5,
        comment: "Minimalist, warm, and deeply satisfying. The dark mode for cooking this was gorgeous.",
      },
      {
        name: "Arthur C.",
        role: "Dad of three",
        rating: 4,
        comment: "Budget-friendly and family approved.",
      },
    ],
    tutorialVideo,
  },
  {
    id: "mediterranean-salmon",
    title: "Mediterranean Lemon Herb Salmon",
    tagline: "Bright, luxurious, and nutrition-forward.",
    description:
      "Oven-roasted salmon with olive tapenade, herb couscous, blistered tomatoes, and citrus yogurt on the side.",
    image: "/images/hero-ricette.png",
    cuisine: "Mediterranean",
    difficulty: "Easy",
    time: 30,
    calories: 510,
    rating: 4.9,
    reviewsCount: 544,
    servings: 2,
    trending: 92,
    spice: "Mild",
    budget: "Premium",
    family: true,
    diets: ["gluten-free", "high-protein", "low-carb"],
    ingredients: [
      { item: "salmon fillets", qty: 2, unit: "pcs" },
      { item: "lemon", qty: 1, unit: "pc" },
      { item: "olive oil", qty: 2, unit: "tbsp" },
      { item: "cherry tomatoes", qty: 1, unit: "cup" },
      { item: "greek yogurt", qty: 0.5, unit: "cup" },
      { item: "cucumber", qty: 1, unit: "pc" },
      { item: "parsley", qty: 0.25, unit: "cup" },
    ],
    steps: [
      {
        title: "Roast the salmon",
        detail: "Brush with olive oil, lemon, and herbs, then roast until just flaky.",
        minutes: 12,
      },
      {
        title: "Blister the tomatoes",
        detail: "Quickly char tomatoes for sweetness and acidity.",
        minutes: 4,
      },
      {
        title: "Whisk the sauce",
        detail: "Combine yogurt, lemon zest, cucumber, and parsley for a cooling contrast.",
        minutes: 5,
      },
      {
        title: "Plate with elegance",
        detail: "Layer salmon with sauce and a clean herb finish.",
        minutes: 3,
      },
    ],
    chefTips: [
      "Rest salmon briefly before plating so the juices settle.",
      "A touch of smoked paprika adds warmth without overpowering the citrus.",
      "Use labneh if you want a thicker sauce texture.",
    ],
    pairings: ["olive tapenade", "mint couscous", "charred zucchini ribbons"],
    sides: ["herb salad", "crispy potatoes", "warm flatbread"],
    drinkPairing: "Lemon rosemary tonic",
    dessertPairing: "Honey citrus semifreddo",
    substitutions: {
      "salmon fillets": "cod, trout, or tofu steaks",
      "greek yogurt": "labneh or dairy-free yogurt",
      parsley: "dill or mint",
    },
    nutrition: {
      protein: 40,
      carbs: 18,
      fat: 28,
    },
    reviews: [
      {
        name: "Paula D.",
        role: "Nutritionist",
        rating: 5,
        comment: "The nutrition detail and serving-size scaling make this feel incredibly useful.",
      },
      {
        name: "Samir A.",
        role: "Weekend host",
        rating: 5,
        comment: "Restaurant-level presentation without the stress.",
      },
    ],
    tutorialVideo,
  },
  {
    id: "pistachio-tiramisu",
    title: "Sicilian Pistachio Tiramisu",
    tagline: "Cloud-soft, indulgent, and celebration ready.",
    description:
      "A premium pistachio and espresso tiramisu layered with mascarpone cream, biscuit sponge, and a dramatic cocoa finish.",
    image: "/images/recipe-dessert.png",
    cuisine: "Italian",
    difficulty: "Advanced",
    time: 45,
    calories: 680,
    rating: 4.9,
    reviewsCount: 436,
    servings: 4,
    trending: 95,
    spice: "Mild",
    budget: "Premium",
    family: true,
    diets: ["vegetarian"],
    ingredients: [
      { item: "mascarpone", qty: 250, unit: "g" },
      { item: "ladyfingers", qty: 12, unit: "pcs" },
      { item: "espresso", qty: 1, unit: "cup" },
      { item: "pistachio cream", qty: 0.5, unit: "cup" },
      { item: "cream", qty: 1, unit: "cup" },
      { item: "cocoa powder", qty: 2, unit: "tbsp" },
    ],
    steps: [
      {
        title: "Whip the cream",
        detail: "Whip until softly structured; avoid over-beating for a refined finish.",
        minutes: 6,
      },
      {
        title: "Fold the filling",
        detail: "Combine mascarpone and pistachio cream, then gently fold in whipped cream.",
        minutes: 8,
      },
      {
        title: "Layer espresso and sponge",
        detail: "Dip ladyfingers briefly, then layer with cream for a balanced soaked texture.",
        minutes: 10,
      },
      {
        title: "Chill and finish",
        detail: "Rest until set, then dust with cocoa just before serving.",
        minutes: 20,
      },
    ],
    chefTips: [
      "Short espresso dips keep the texture elegant rather than soggy.",
      "Crushed pistachios add welcome contrast on top.",
      "A pinch of sea salt wakes up the sweetness beautifully.",
    ],
    pairings: ["orange zest", "dark chocolate shards", "espresso caramel"],
    sides: ["berries", "vanilla cream", "hazelnut biscotti"],
    drinkPairing: "Iced shaken espresso",
    dessertPairing: "Already dessert perfection",
    substitutions: {
      mascarpone: "cream cheese plus heavy cream",
      "pistachio cream": "almond cream",
      ladyfingers: "sponge cake slices",
    },
    nutrition: {
      protein: 11,
      carbs: 44,
      fat: 34,
    },
    reviews: [
      {
        name: "Giada M.",
        role: "Pastry creator",
        rating: 5,
        comment: "Elegant and precise. The step timers make dessert work far less intimidating.",
      },
      {
        name: "Helen F.",
        role: "Community member",
        rating: 5,
        comment: "Saved it instantly and sent it to three friends.",
      },
    ],
    tutorialVideo,
  },
];

const communitySeed: CommunityPost[] = [
  {
    id: 1,
    name: "Giulia Moretti",
    role: "Pasta Alchemist",
    handle: "@giuliaatelier",
    image: "/images/hero-ricette.png",
    caption: "Shared a burrata bucatini plated with basil oil pearls and charred sourdough on the side.",
    likes: 1240,
    comments: 48,
    followers: "89k",
  },
  {
    id: 2,
    name: "Ryo Tanaka",
    role: "Broth Specialist",
    handle: "@ryocooks",
    image: "/images/recipe-risotto.png",
    caption: "My miso mushroom udon tonight: softer broth, deeper mushroom sear, extra sesame aroma.",
    likes: 932,
    comments: 33,
    followers: "51k",
  },
  {
    id: 3,
    name: "Noah Carter",
    role: "Weeknight Hero",
    handle: "@smartpantrynoah",
    image: "/images/recipe-chicken.png",
    caption: "Ricette turned leftover chicken, rice, and cheese into a genuinely excellent comfort bowl.",
    likes: 788,
    comments: 25,
    followers: "24k",
  },
];

const faqItems = [
  {
    question: "How does Ricette AI match recipes from pantry ingredients?",
    answer:
      "Ricette analyzes what you already have, checks flavor compatibility, ranks recipes by likely success, highlights what is missing, and proposes substitutions so you can cook with confidence instead of guesswork.",
  },
  {
    question: "Can I filter by dietary needs and cuisine at the same time?",
    answer:
      "Yes. Dietary preferences, cuisine, time, calories, difficulty, spice level, budget, family suitability, and protein goals can be combined to create highly specific discovery flows.",
  },
  {
    question: "Is the cooking mode actually useful while I am in the kitchen?",
    answer:
      "Cooking mode enlarges each instruction, tracks progress, starts timers in one tap, supports optional voice guidance, and strips away distractions so the recipe feels easy to follow with messy hands.",
  },
  {
    question: "What makes the AI generator different from a typical recipe form?",
    answer:
      "It does more than list ingredients. It creates coherent steps, nutritional estimates, plating notes, flavor insights, substitutions, and creative improvements based on what you enter.",
  },
];

const testimonials = [
  {
    quote:
      "Ricette feels like a luxury operating system for dinner. The search, visuals, and cooking flow are absurdly polished.",
    name: "Sofia Marino",
    role: "Founder, Studio Alba",
  },
  {
    quote:
      "The pantry intelligence is what sold me. It makes leftovers feel intentional, creative, and premium.",
    name: "Omar Rahman",
    role: "Head of Product, Northlane",
  },
  {
    quote:
      "It behaves like a real startup product, not a demo. I saved three recipes before I even finished exploring.",
    name: "Tara Wells",
    role: "Creative Strategist",
  },
];

const weekPlan = [
  { day: "Mon", meal: "Tuscan Garlic Chicken Risotto" },
  { day: "Tue", meal: "Kyoto Miso Mushroom Udon" },
  { day: "Wed", meal: "Mediterranean Lemon Herb Salmon" },
  { day: "Thu", meal: "Seoul Fire Rice Bowl" },
  { day: "Fri", meal: "Truffle Tomato Burrata Bucatini" },
  { day: "Sat", meal: "Chef's night off" },
  { day: "Sun", meal: "Sicilian Pistachio Tiramisu" },
];

const ingredientAliases: Record<string, string[]> = {
  chicken: ["chicken", "poultry"],
  rice: ["rice", "arborio", "jasmine", "basmati"],
  cheese: ["cheese", "parmesan", "pecorino", "burrata", "mascarpone", "mozzarella"],
  egg: ["egg", "eggs"],
  eggs: ["egg", "eggs"],
  garlic: ["garlic"],
  tomato: ["tomato", "tomatoes", "cherry tomatoes"],
  mushroom: ["mushroom", "mushrooms"],
  salmon: ["salmon", "fish"],
  pasta: ["pasta", "bucatini", "udon", "noodles", "ladyfingers"],
  yogurt: ["yogurt", "greek yogurt", "labneh"],
};

const incompatibleRules = [
  {
    pair: ["fish", "chocolate"],
    note: "Chocolate can overwhelm delicate seafood and create a muddy finish.",
    fix: "Try lemon zest, capers, or browned butter instead of cocoa-based depth.",
  },
  {
    pair: ["tuna", "milk"],
    note: "Milk often flattens tuna's briny clarity and can taste chalky when heated.",
    fix: "Use olive oil, yogurt, or citrus aioli for creaminess instead.",
  },
  {
    pair: ["strawberry", "soy sauce"],
    note: "This can turn metallic unless carefully balanced with acid and sweetness.",
    fix: "Swap soy for balsamic or miso-honey glaze if fruit is central.",
  },
];

const navItems = [
  { id: "home", label: "Home", icon: Home },
  { id: "discover", label: "Discover", icon: Compass },
  { id: "recipe", label: "Recipe", icon: ScrollText },
  { id: "cooking", label: "Cooking Mode", icon: TimerReset },
  { id: "community", label: "Community", icon: Users },
  { id: "dashboard", label: "Dashboard", icon: LayoutGrid },
] as const;

const DIETS = ["All", "vegetarian", "vegan", "halal", "gluten-free", "keto", "dairy-free", "low-carb", "high-protein"];
const CUISINES = ["All", "Italian", "Japanese", "Korean", "Chinese", "Mexican", "Mediterranean", "American", "Indian"];
const TIME_FILTERS = ["Any", "Under 20 mins", "Under 30 mins", "Under 45 mins"];
const CALORIE_FILTERS = ["Any", "Under 450", "450-600", "600+"];
const BUDGET_FILTERS = ["All", "Budget", "Balanced", "Premium"];
const SPICE_FILTERS = ["All", "Mild", "Medium", "Hot"];
const DIFFICULTY_FILTERS = ["All", "Easy", "Medium", "Advanced"];

function normalize(value: string) {
  return value.toLowerCase().replace(/[^a-z0-9\s-]/g, "").trim();
}

function parseIngredients(value: string) {
  return value
    .split(/,|\n| and /gi)
    .map((item) => normalize(item))
    .filter(Boolean);
}

function titleCase(value: string) {
  return value
    .split(" ")
    .filter(Boolean)
    .map((word) => word.charAt(0).toUpperCase() + word.slice(1))
    .join(" ");
}

function formatQty(qty: number) {
  return Number.isInteger(qty) ? String(qty) : qty.toFixed(1);
}

function formatTime(seconds: number) {
  const mins = Math.floor(seconds / 60);
  const secs = seconds % 60;
  return `${mins}:${String(secs).padStart(2, "0")}`;
}

function inferCategory(item: string) {
  const token = normalize(item);
  if (["salmon", "tuna", "cod", "anchovy", "fish", "trout"].some((entry) => token.includes(entry))) return "fish";
  if (["milk", "cream", "whole milk"].some((entry) => token.includes(entry))) return "milk";
  if (["chocolate", "cocoa"].some((entry) => token.includes(entry))) return "chocolate";
  if (["strawberry", "berries"].some((entry) => token.includes(entry))) return "strawberry";
  return token;
}

function ingredientMatch(ingredient: string, pantry: string[]) {
  const normalizedIngredient = normalize(ingredient);
  return pantry.some((entry) => {
    const normalizedEntry = normalize(entry);
    const aliases = ingredientAliases[normalizedEntry] ?? [normalizedEntry];
    return aliases.some(
      (alias) => normalizedIngredient.includes(alias) || alias.includes(normalizedIngredient),
    );
  });
}

function rankRecipes(pantry: string[]): RankedRecipe[] {
  return recipes
    .map((recipe) => {
      const matched = recipe.ingredients
        .filter((ingredient) => ingredientMatch(ingredient.item, pantry))
        .map((ingredient) => ingredient.item);
      const missing = recipe.ingredients
        .filter((ingredient) => !ingredientMatch(ingredient.item, pantry))
        .map((ingredient) => ingredient.item);
      const match = pantry.length
        ? Math.min(
            98,
            Math.max(36, Math.round((matched.length / Math.max(1, Math.min(recipe.ingredients.length, pantry.length + 2))) * 100)),
          )
        : recipe.trending;

      return {
        recipe,
        matched,
        missing,
        match,
        substitutes: missing.slice(0, 3).map((item) => `${item} → ${recipe.substitutions[item] ?? "chef's choice pantry swap"}`),
      };
    })
    .sort((a, b) => b.match - a.match || b.recipe.rating - a.recipe.rating);
}

function createAiRecipe(ingredients: string[]): GeneratedRecipe {
  const safeIngredients = ingredients.length ? ingredients : ["tomatoes", "garlic", "olive oil"];
  const primary = titleCase(safeIngredients[0]);
  const secondary = titleCase(safeIngredients[1] ?? "Garden");
  const cuisine = safeIngredients.some((item) => ["miso", "soy sauce", "sesame", "gochujang", "udon"].includes(item))
    ? "Tokyo"
    : safeIngredients.some((item) => ["basil", "tomatoes", "parmesan", "olive oil", "pasta"].includes(item))
      ? "Italian"
      : safeIngredients.some((item) => ["cumin", "lime", "beans", "avocado"].includes(item))
        ? "Modern Latin"
        : "Ricette";

  const substitutions = safeIngredients.slice(0, 3).map((item) => {
    const swap =
      recipes.flatMap((recipe) => Object.entries(recipe.substitutions)).find(([key]) => normalize(key).includes(normalize(item)))?.[1] ??
      "olive oil, herbs, or citrus-led pantry flex";
    return `${titleCase(item)} → ${swap}`;
  });

  return {
    title: `${cuisine} ${primary} ${secondary} Atelier Bowl`,
    cuisine,
    description:
      "An AI-shaped recipe concept built from your ingredients with balance in texture, aromatics, and plating. Designed to feel restaurant-ready without becoming impractical at home.",
    flavorProfile: [
      "savory depth",
      safeIngredients.some((item) => item.includes("lemon") || item.includes("tomato")) ? "bright acidity" : "gentle sweetness",
      safeIngredients.some((item) => item.includes("chili") || item.includes("gochujang")) ? "warming heat" : "herbal freshness",
      "creamy finish",
    ],
    steps: [
      `Prep ${safeIngredients.slice(0, 4).join(", ")} into bite-sized pieces and build a mise-en-place station for smooth cooking.`,
      "Start with aromatics in olive oil or butter, then layer your most robust ingredient to create browning and depth.",
      "Add supporting ingredients in stages so textures stay distinct, then bring everything together with a glossy sauce or finishing liquid.",
      "Taste for salt, acid, and texture. Adjust with citrus, herbs, pepper, or a crunchy garnish to sharpen the final profile.",
      "Plate with height and contrast. Finish with a drizzle, fresh herbs, and a final seasoning touch for a premium presentation.",
    ],
    substitutions,
    plating:
      "Serve in a wide shallow bowl, sweep the sauce in a crescent motion, stack the hero ingredient with height, and finish with green herbs plus a warm accent oil.",
    tips: [
      "Keep one crunchy element for contrast, even if the dish is mostly soft and comforting.",
      "If the recipe feels flat, add acid before adding more salt.",
      "Use a warm plate for saucy dishes to preserve gloss and aroma.",
    ],
    nutrition: {
      protein: 16 + safeIngredients.length * 4,
      carbs: 20 + safeIngredients.length * 6,
      fat: 10 + safeIngredients.length * 3,
      calories: 340 + safeIngredients.length * 70,
    },
  };
}

function AnimatedNumber({ value, suffix = "", prefix = "" }: { value: number; suffix?: string; prefix?: string }) {
  const [count, setCount] = useState(0);

  useEffect(() => {
    let frame = 0;
    const totalFrames = 40;
    const step = () => {
      frame += 1;
      const progress = frame / totalFrames;
      setCount(Math.round(value * progress));
      if (frame < totalFrames) {
        window.requestAnimationFrame(step);
      }
    };
    const id = window.requestAnimationFrame(step);
    return () => window.cancelAnimationFrame(id);
  }, [value]);

  return (
    <span>
      {prefix}
      {count}
      {suffix}
    </span>
  );
}

function SectionHeading({
  eyebrow,
  title,
  description,
  action,
}: {
  eyebrow: string;
  title: string;
  description: string;
  action?: ReactNode;
}) {
  return (
    <div className="flex flex-col gap-4 md:flex-row md:items-end md:justify-between">
      <div className="max-w-2xl space-y-3">
        <span className="inline-flex items-center gap-2 rounded-full border border-white/12 bg-white/6 px-3 py-1 text-xs font-semibold uppercase tracking-[0.28em] text-[color:var(--muted)]">
          <Sparkles className="h-3.5 w-3.5 text-[var(--accent-3)]" />
          {eyebrow}
        </span>
        <h2 className="font-display text-3xl leading-tight md:text-5xl">{title}</h2>
        <p className="text-sm leading-7 text-[color:var(--muted)] md:text-base">{description}</p>
      </div>
      {action}
    </div>
  );
}

function PageShell({ children }: { children: ReactNode }) {
  return (
    <motion.div
      initial={{ opacity: 0, y: 20 }}
      animate={{ opacity: 1, y: 0 }}
      exit={{ opacity: 0, y: -16 }}
      transition={{ duration: 0.45, ease: [0.22, 1, 0.36, 1] }}
      className="space-y-10"
    >
      {children}
    </motion.div>
  );
}

function App() {
  const [activePage, setActivePage] = useState<Page>("home");
  const [darkMode, setDarkMode] = useState(true);
  const [heroIndex, setHeroIndex] = useState(0);
  const [ingredientInput, setIngredientInput] = useState("chicken, rice, eggs, cheese, garlic");
  const [appliedIngredients, setAppliedIngredients] = useState<string[]>(["chicken", "rice", "eggs", "cheese", "garlic"]);
  const [discoverSearch, setDiscoverSearch] = useState("");
  const [isSearching, setIsSearching] = useState(false);
  const [dietFilter, setDietFilter] = useState("All");
  const [cuisineFilter, setCuisineFilter] = useState("All");
  const [timeFilter, setTimeFilter] = useState("Any");
  const [calorieFilter, setCalorieFilter] = useState("Any");
  const [budgetFilter, setBudgetFilter] = useState("All");
  const [spiceFilter, setSpiceFilter] = useState("All");
  const [difficultyFilter, setDifficultyFilter] = useState("All");
  const [familyOnly, setFamilyOnly] = useState(false);
  const [highProteinOnly, setHighProteinOnly] = useState(false);
  const [selectedRecipeId, setSelectedRecipeId] = useState(recipes[0].id);
  const [savedRecipes, setSavedRecipes] = useState<string[]>(["truffle-bucatini-burrata", "mediterranean-salmon"]);
  const [ingredientChecks, setIngredientChecks] = useState<Record<string, boolean>>({});
  const [servingMultiplier, setServingMultiplier] = useState(1);
  const [cookStepIndex, setCookStepIndex] = useState(0);
  const [timerSeconds, setTimerSeconds] = useState<number | null>(null);
  const [voiceGuidance, setVoiceGuidance] = useState(false);
  const [autoScroll, setAutoScroll] = useState(true);
  const [voiceStatus, setVoiceStatus] = useState("Voice search");
  const [aiGeneratorInput, setAiGeneratorInput] = useState("tomatoes, basil, chickpeas, garlic, lemon");
  const [generatedRecipe, setGeneratedRecipe] = useState<GeneratedRecipe>(() =>
    createAiRecipe(parseIngredients("tomatoes, basil, chickpeas, garlic, lemon")),
  );
  const [isGenerating, setIsGenerating] = useState(false);
  const [communityPosts, setCommunityPosts] = useState<CommunityPost[]>(communitySeed);
  const [postComposer, setPostComposer] = useState("");
  const [pantryItems, setPantryItems] = useState<string[]>(["chicken", "rice", "garlic", "parmesan", "eggs", "olive oil"]);
  const [pantryField, setPantryField] = useState("");
  const [groceryChecks, setGroceryChecks] = useState<Record<string, boolean>>({});
  const [faqOpen, setFaqOpen] = useState<number | null>(0);
  const [chatOpen, setChatOpen] = useState(true);
  const [chatInput, setChatInput] = useState("");
  const [chatMessages, setChatMessages] = useState<ChatMessage[]>([
    {
      role: "assistant",
      text: "Ciao — I’m your Ricette AI assistant. Ask for substitutions, timing, pairings, pantry ideas, or plating help.",
    },
  ]);

  const { scrollY } = useScroll();
  const heroY = useTransform(scrollY, [0, 700], [0, 160]);
  const heroScale = useTransform(scrollY, [0, 500], [1, 1.08]);

  useEffect(() => {
    const interval = window.setInterval(() => {
      setHeroIndex((current) => (current + 1) % heroFrames.length);
    }, 4200);
    return () => window.clearInterval(interval);
  }, []);

  useEffect(() => {
    if (timerSeconds == null || timerSeconds <= 0) return;
    const interval = window.setInterval(() => {
      setTimerSeconds((current) => {
        if (current == null) return current;
        return current > 0 ? current - 1 : 0;
      });
    }, 1000);
    return () => window.clearInterval(interval);
  }, [timerSeconds]);

  useEffect(() => {
    if (!voiceGuidance || activePage !== "cooking") return;
    const selectedRecipe = recipes.find((recipe) => recipe.id === selectedRecipeId) ?? recipes[0];
    const currentStep = selectedRecipe.steps[cookStepIndex];
    if (!currentStep || typeof window === "undefined" || !("speechSynthesis" in window)) return;
    window.speechSynthesis.cancel();
    const utterance = new SpeechSynthesisUtterance(`${currentStep.title}. ${currentStep.detail}`);
    utterance.rate = 1;
    utterance.pitch = 1;
    window.speechSynthesis.speak(utterance);
  }, [voiceGuidance, cookStepIndex, activePage, selectedRecipeId]);

  useEffect(() => {
    if (autoScroll && activePage === "cooking") {
      window.scrollTo({ top: 0, behavior: "smooth" });
    }
  }, [cookStepIndex, autoScroll, activePage]);

  useEffect(() => {
    window.scrollTo({ top: 0, behavior: "smooth" });
  }, [activePage]);

  const themeStyle = useMemo(
    () =>
      ({
        ["--bg" as string]: darkMode ? "#090707" : "#f6efe7",
        ["--text" as string]: darkMode ? "#fff7ef" : "#1d1511",
        ["--muted" as string]: darkMode ? "#d2c4b6" : "#64564a",
        ["--border" as string]: darkMode ? "rgba(255,255,255,0.10)" : "rgba(93,71,56,0.12)",
        ["--card" as string]: darkMode ? "rgba(18,14,13,0.72)" : "rgba(255,252,247,0.78)",
        ["--card-strong" as string]: darkMode ? "rgba(34,25,22,0.92)" : "rgba(255,255,255,0.92)",
        ["--shadow" as string]: darkMode ? "rgba(0,0,0,0.35)" : "rgba(146,109,81,0.18)",
        ["--accent" as string]: "#d74b39",
        ["--accent-2" as string]: "#7d8f56",
        ["--accent-3" as string]: "#f3a14d",
      }) as CSSProperties,
    [darkMode],
  );

  const rankedRecipes = useMemo(() => rankRecipes(appliedIngredients), [appliedIngredients]);
  const selectedRecipe = recipes.find((recipe) => recipe.id === selectedRecipeId) ?? recipes[0];
  const selectedRanked = rankedRecipes.find((item) => item.recipe.id === selectedRecipe.id);
  const currentCookingStep = selectedRecipe.steps[cookStepIndex] ?? selectedRecipe.steps[0];

  const discoveredRecipes = useMemo(() => {
    return rankedRecipes.filter(({ recipe }) => {
      const textSearch = `${recipe.title} ${recipe.description} ${recipe.cuisine} ${recipe.diets.join(" ")}`.toLowerCase();
      const searchHit = discoverSearch ? textSearch.includes(discoverSearch.toLowerCase()) : true;
      const dietHit = dietFilter === "All" ? true : recipe.diets.includes(dietFilter);
      const cuisineHit = cuisineFilter === "All" ? true : recipe.cuisine === cuisineFilter;
      const timeHit =
        timeFilter === "Any"
          ? true
          : timeFilter === "Under 20 mins"
            ? recipe.time <= 20
            : timeFilter === "Under 30 mins"
              ? recipe.time <= 30
              : recipe.time <= 45;
      const calorieHit =
        calorieFilter === "Any"
          ? true
          : calorieFilter === "Under 450"
            ? recipe.calories < 450
            : calorieFilter === "450-600"
              ? recipe.calories >= 450 && recipe.calories <= 600
              : recipe.calories > 600;
      const budgetHit = budgetFilter === "All" ? true : recipe.budget === budgetFilter;
      const spiceHit = spiceFilter === "All" ? true : recipe.spice === spiceFilter;
      const difficultyHit = difficultyFilter === "All" ? true : recipe.difficulty === difficultyFilter;
      const familyHit = familyOnly ? recipe.family : true;
      const proteinHit = highProteinOnly ? recipe.nutrition.protein >= 30 : true;
      return searchHit && dietHit && cuisineHit && timeHit && calorieHit && budgetHit && spiceHit && difficultyHit && familyHit && proteinHit;
    });
  }, [
    rankedRecipes,
    discoverSearch,
    dietFilter,
    cuisineFilter,
    timeFilter,
    calorieFilter,
    budgetFilter,
    spiceFilter,
    difficultyFilter,
    familyOnly,
    highProteinOnly,
  ]);

  const aiWarnings = useMemo(() => {
    const categories = new Set(appliedIngredients.map(inferCategory));
    return incompatibleRules.filter((rule) => rule.pair.every((item) => categories.has(item)));
  }, [appliedIngredients]);

  const savedRecipeObjects = useMemo(
    () => recipes.filter((recipe) => savedRecipes.includes(recipe.id)),
    [savedRecipes],
  );

  const personalizedSuggestions = useMemo(
    () => rankRecipes(pantryItems).slice(0, 3),
    [pantryItems],
  );

  function handleFindRecipes() {
    setIsSearching(true);
    const nextIngredients = parseIngredients(ingredientInput);
    window.setTimeout(() => {
      setAppliedIngredients(nextIngredients);
      setIsSearching(false);
      setActivePage("discover");
    }, 700);
  }

  function handleVoiceSearch() {
    const SpeechRecognitionClass =
      typeof window !== "undefined"
        ? ((window as Window & { webkitSpeechRecognition?: new () => any; SpeechRecognition?: new () => any }).SpeechRecognition ||
          (window as Window & { webkitSpeechRecognition?: new () => any; SpeechRecognition?: new () => any }).webkitSpeechRecognition)
        : undefined;

    if (!SpeechRecognitionClass) {
      setVoiceStatus("Voice unavailable");
      window.setTimeout(() => setVoiceStatus("Voice search"), 1800);
      return;
    }

    const recognition = new SpeechRecognitionClass();
    recognition.lang = "en-US";
    recognition.interimResults = false;
    recognition.maxAlternatives = 1;
    setVoiceStatus("Listening...");
    recognition.onresult = (event: any) => {
      const transcript = event.results?.[0]?.[0]?.transcript ?? "";
      setIngredientInput(transcript);
      setVoiceStatus("Captured");
      window.setTimeout(() => setVoiceStatus("Voice search"), 1600);
    };
    recognition.onerror = () => {
      setVoiceStatus("Try again");
      window.setTimeout(() => setVoiceStatus("Voice search"), 1600);
    };
    recognition.onend = () => {
      window.setTimeout(() => setVoiceStatus("Voice search"), 1600);
    };
    recognition.start();
  }

  function toggleSaveRecipe(recipeId: string) {
    setSavedRecipes((current) =>
      current.includes(recipeId) ? current.filter((id) => id !== recipeId) : [...current, recipeId],
    );
  }

  function startCooking(recipeId: string) {
    setSelectedRecipeId(recipeId);
    setCookStepIndex(0);
    setTimerSeconds(null);
    setActivePage("cooking");
  }

  function openRecipe(recipeId: string) {
    setSelectedRecipeId(recipeId);
    setCookStepIndex(0);
    setActivePage("recipe");
  }

  function generateRecipe() {
    setIsGenerating(true);
    const ingredients = parseIngredients(aiGeneratorInput);
    window.setTimeout(() => {
      setGeneratedRecipe(createAiRecipe(ingredients));
      setIsGenerating(false);
    }, 900);
  }

  function addCommunityPost(event: FormEvent) {
    event.preventDefault();
    if (!postComposer.trim()) return;
    setCommunityPosts((current) => [
      {
        id: Date.now(),
        name: "You",
        role: "Ricette Member",
        handle: "@you",
        image: "/images/recipe-dessert.png",
        caption: postComposer,
        likes: 0,
        comments: 0,
        followers: "1",
      },
      ...current,
    ]);
    setPostComposer("");
  }

  function toggleLikePost(id: number) {
    setCommunityPosts((current) =>
      current.map((post) =>
        post.id === id
          ? { ...post, liked: !post.liked, likes: post.liked ? post.likes - 1 : post.likes + 1 }
          : post,
      ),
    );
  }

  function addPantryItem(event?: FormEvent) {
    event?.preventDefault();
    if (!pantryField.trim()) return;
    const items = parseIngredients(pantryField).filter((item) => !pantryItems.includes(item));
    if (!items.length) return;
    setPantryItems((current) => [...current, ...items]);
    setPantryField("");
  }

  function removePantryItem(item: string) {
    setPantryItems((current) => current.filter((entry) => entry !== item));
  }

  function sendChat(customText?: string) {
    const prompt = (customText ?? chatInput).trim();
    if (!prompt) return;
    const lower = prompt.toLowerCase();
    const selected = selectedRecipe;
    let response =
      "Balance salt, acid, fat, and texture. Try brightening the dish with lemon, herbs, or a crisp topping for a more complete result.";

    if (lower.includes("substitute") || lower.includes("swap")) {
      const pair = Object.entries(selected.substitutions)[0];
      response = pair
        ? `For ${pair[0]}, try ${pair[1]}. If you want a closer texture match, I can also suggest a flavor-first alternative.`
        : "For substitutions, I recommend keeping the same texture role first, then adjusting seasoning at the finish.";
    } else if (lower.includes("timer") || lower.includes("how long")) {
      response = `${selected.title} takes about ${selected.time} minutes overall. The current step is ideal for a ${currentCookingStep.minutes}-minute timer.`;
    } else if (lower.includes("pair") || lower.includes("drink") || lower.includes("side")) {
      response = `Pair it with ${selected.drinkPairing}, add ${selected.sides[0]}, and finish with ${selected.dessertPairing.toLowerCase()} for a complete menu.`;
    } else if (lower.includes("pantry") || lower.includes("what can i make")) {
      const top = rankedRecipes[0];
      response = top
        ? `From your pantry, I’d start with ${top.recipe.title} at ${top.match}% compatibility. You’re mainly missing ${top.missing.slice(0, 2).join(" and ") || "very little"}.`
        : "Add a few pantry ingredients and I’ll suggest the best recipe match instantly.";
    } else if (lower.includes("plate") || lower.includes("presentation")) {
      response = "Use a wide plate, keep one area clean, stack the hero element slightly off-center, and finish with a glossy oil or herb shower for a premium look.";
    }

    setChatMessages((current) => [...current, { role: "user", text: prompt }, { role: "assistant", text: response }]);
    setChatInput("");
  }

  const panelClass =
    "rounded-[28px] border border-[color:var(--border)] bg-[var(--card)] backdrop-blur-2xl shadow-[0_20px_80px_var(--shadow)]";
  const buttonPrimary =
    "inline-flex items-center justify-center gap-2 rounded-full bg-[linear-gradient(135deg,var(--accent),#f47a41)] px-5 py-3 text-sm font-semibold text-white shadow-[0_18px_40px_rgba(215,75,57,0.35)] transition duration-300 hover:-translate-y-0.5 hover:shadow-[0_24px_60px_rgba(215,75,57,0.42)]";
  const buttonSecondary =
    "inline-flex items-center justify-center gap-2 rounded-full border border-[color:var(--border)] bg-white/5 px-5 py-3 text-sm font-semibold text-[var(--text)] transition duration-300 hover:-translate-y-0.5 hover:bg-white/10";

  return (
    <div style={themeStyle} className="min-h-screen overflow-x-hidden bg-[var(--bg)] text-[var(--text)] transition-colors duration-700">
      <div className="pointer-events-none fixed inset-0 overflow-hidden">
        <div className="absolute -left-24 top-16 h-72 w-72 rounded-full bg-[radial-gradient(circle,_rgba(217,75,57,0.28),_transparent_72%)] blur-3xl" />
        <div className="absolute right-0 top-1/3 h-[28rem] w-[28rem] rounded-full bg-[radial-gradient(circle,_rgba(125,143,86,0.18),_transparent_72%)] blur-3xl" />
        <div className="absolute bottom-0 left-1/3 h-[24rem] w-[24rem] rounded-full bg-[radial-gradient(circle,_rgba(243,161,77,0.18),_transparent_72%)] blur-3xl" />
      </div>

      <header className="fixed inset-x-0 top-0 z-40 px-4 py-4 md:px-8">
        <div className="mx-auto flex max-w-7xl items-center justify-between rounded-full border border-[color:var(--border)] bg-[color:var(--card-strong)] px-4 py-3 backdrop-blur-2xl shadow-[0_16px_60px_var(--shadow)] md:px-6">
          <button className="flex items-center gap-3" onClick={() => setActivePage("home")}>
            <div className="flex h-11 w-11 items-center justify-center rounded-2xl bg-[linear-gradient(135deg,var(--accent),#f39b46)] text-white shadow-[0_12px_30px_rgba(215,75,57,0.35)]">
              <ChefHat className="h-5 w-5" />
            </div>
            <div className="text-left">
              <p className="font-display text-xl">Ricette</p>
              <p className="text-xs uppercase tracking-[0.28em] text-[color:var(--muted)]">Cook with passion, share with love</p>
            </div>
          </button>

          <nav className="hidden items-center gap-1 xl:flex">
            {navItems.map((item) => {
              const Icon = item.icon;
              const active = activePage === item.id;
              return (
                <button
                  key={item.id}
                  onClick={() => setActivePage(item.id as Page)}
                  className={cn(
                    "inline-flex items-center gap-2 rounded-full px-4 py-2 text-sm transition duration-300",
                    active ? "bg-white/12 text-white" : "text-[color:var(--muted)] hover:bg-white/8 hover:text-[var(--text)]",
                  )}
                >
                  <Icon className="h-4 w-4" />
                  {item.label}
                </button>
              );
            })}
          </nav>

          <div className="flex items-center gap-2 md:gap-3">
            <button onClick={handleVoiceSearch} className={cn(buttonSecondary, "px-4 py-2.5")}> 
              <Mic className="h-4 w-4" />
              <span className="hidden md:inline">{voiceStatus}</span>
            </button>
            <button onClick={() => setDarkMode((current) => !current)} className={cn(buttonSecondary, "px-4 py-2.5")}>
              {darkMode ? <SunMedium className="h-4 w-4" /> : <MoonStar className="h-4 w-4" />}
              <span className="hidden md:inline">{darkMode ? "Light mode" : "Dark mode"}</span>
            </button>
          </div>
        </div>
      </header>

      <main className="relative z-10 mx-auto max-w-7xl px-4 pb-28 pt-28 md:px-8">
        <AnimatePresence mode="wait">
          {activePage === "home" && (
            <PageShell key="home">
              <section className="relative overflow-hidden rounded-[40px] border border-white/10 bg-black text-white shadow-[0_24px_100px_rgba(0,0,0,0.42)]">
                <motion.div style={{ y: heroY, scale: heroScale }} className="absolute inset-0">
                  <AnimatePresence mode="wait">
                    <motion.div
                      key={heroIndex}
                      initial={{ opacity: 0, scale: 1.06 }}
                      animate={{ opacity: 1, scale: 1 }}
                      exit={{ opacity: 0, scale: 1.04 }}
                      transition={{ duration: 1.2, ease: "easeOut" }}
                      className="absolute inset-0 bg-cover bg-center"
                      style={{ backgroundImage: `url(${heroFrames[heroIndex]})` }}
                    />
                  </AnimatePresence>
                </motion.div>
                <div className="absolute inset-0 bg-[linear-gradient(135deg,rgba(8,5,5,0.86),rgba(8,5,5,0.42),rgba(8,5,5,0.82))]" />
                <div className="absolute inset-0 bg-[radial-gradient(circle_at_top,_rgba(215,75,57,0.28),_transparent_32%)]" />

                {["Tomato", "Basil", "Olive Oil", "Ricotta", "Saffron"].map((item, index) => (
                  <motion.div
                    key={item}
                    initial={{ opacity: 0, y: 18 }}
                    animate={{ opacity: 1, y: [0, -10, 0] }}
                    transition={{ duration: 4 + index, repeat: Number.POSITIVE_INFINITY, delay: index * 0.45 }}
                    className="absolute hidden rounded-full border border-white/15 bg-white/10 px-3 py-2 text-xs font-medium text-white/90 backdrop-blur-xl lg:block"
                    style={{
                      top: `${18 + index * 13}%`,
                      right: index % 2 === 0 ? `${8 + index * 4}%` : undefined,
                      left: index % 2 !== 0 ? `${6 + index * 4}%` : undefined,
                    }}
                  >
                    ✦ {item}
                  </motion.div>
                ))}

                <div className="relative grid gap-10 px-6 py-10 md:px-10 md:py-14 xl:grid-cols-[1.25fr_0.75fr] xl:px-14 xl:py-20">
                  <div className="max-w-3xl space-y-8">
                    <div className="inline-flex items-center gap-2 rounded-full border border-white/15 bg-white/10 px-4 py-2 text-xs font-semibold uppercase tracking-[0.28em] text-white/75 backdrop-blur-xl">
                      <WandSparkles className="h-4 w-4 text-[var(--accent-3)]" />
                      AI-powered recipe discovery made simple
                    </div>
                    <div className="space-y-5">
                      <h1 className="font-display text-5xl leading-[0.95] md:text-7xl xl:text-[5.5rem]">
                        Cook with passion,
                        <span className="block bg-[linear-gradient(135deg,#fff3e7,#f2b46d,#fdd5aa)] bg-clip-text text-transparent">
                          share with love
                        </span>
                      </h1>
                      <p className="max-w-2xl text-base leading-8 text-white/76 md:text-lg">
                        Ricette is a premium AI recipe and cooking platform designed for modern kitchens — matching ingredients you already have to elegant dishes, creative substitutions, pairings, and immersive cooking workflows.
                      </p>
                    </div>

                    <div className="space-y-4 rounded-[28px] border border-white/14 bg-white/10 p-4 backdrop-blur-2xl md:p-6">
                      <div className="flex flex-col gap-3 xl:flex-row">
                        <div className="relative flex-1">
                          <Search className="pointer-events-none absolute left-4 top-1/2 h-5 w-5 -translate-y-1/2 text-white/45" />
                          <input
                            value={ingredientInput}
                            onChange={(event) => setIngredientInput(event.target.value)}
                            placeholder="Enter ingredients like chicken, rice, garlic..."
                            className="h-14 w-full rounded-2xl border border-white/12 bg-black/20 pl-12 pr-4 text-sm text-white outline-none placeholder:text-white/45 focus:border-white/25"
                          />
                        </div>
                        <button onClick={handleFindRecipes} className={cn(buttonPrimary, "h-14 px-6")}> 
                          Find Recipes
                          <ArrowRight className="h-4 w-4" />
                        </button>
                        <button onClick={() => setActivePage("discover")} className={cn(buttonSecondary, "h-14 px-6 text-white")}> 
                          Explore Trending
                        </button>
                      </div>
                      <div className="flex flex-wrap gap-2">
                        {[
                          "chicken, rice, eggs, cheese",
                          "tomatoes, basil, burrata",
                          "salmon, lemon, yogurt",
                          "mushrooms, miso, noodles",
                        ].map((preset) => (
                          <button
                            key={preset}
                            onClick={() => setIngredientInput(preset)}
                            className="rounded-full border border-white/12 bg-white/6 px-3 py-2 text-xs text-white/80 transition hover:bg-white/12"
                          >
                            {preset}
                          </button>
                        ))}
                      </div>
                    </div>

                    <div className="grid gap-4 sm:grid-cols-3">
                      {[
                        { label: "Compatibility accuracy", value: 96, suffix: "%" },
                        { label: "Curated cuisines", value: 32, suffix: "+" },
                        { label: "Creator community", value: 18, suffix: "k" },
                      ].map((stat) => (
                        <div key={stat.label} className="rounded-[24px] border border-white/12 bg-white/8 p-4 backdrop-blur-xl">
                          <p className="text-3xl font-semibold text-white">
                            <AnimatedNumber value={stat.value} suffix={stat.suffix} />
                          </p>
                          <p className="mt-1 text-sm text-white/65">{stat.label}</p>
                        </div>
                      ))}
                    </div>
                  </div>

                  <div className="flex flex-col gap-5 xl:items-end">
                    <motion.div
                      whileHover={{ y: -6 }}
                      className="w-full max-w-md rounded-[28px] border border-white/12 bg-[linear-gradient(180deg,rgba(255,255,255,0.14),rgba(255,255,255,0.07))] p-5 backdrop-blur-2xl"
                    >
                      <div className="mb-4 flex items-center justify-between text-sm text-white/70">
                        <span className="inline-flex items-center gap-2 rounded-full bg-white/10 px-3 py-1">
                          <Bot className="h-4 w-4 text-[var(--accent-3)]" />
                          AI pantry pulse
                        </span>
                        <span>Live</span>
                      </div>
                      <div className="space-y-4">
                        {rankedRecipes.slice(0, 3).map((item) => (
                          <div key={item.recipe.id} className="rounded-2xl border border-white/10 bg-black/20 p-4">
                            <div className="mb-2 flex items-center justify-between gap-3">
                              <p className="font-medium text-white">{item.recipe.title}</p>
                              <span className="rounded-full bg-[var(--accent)]/25 px-2.5 py-1 text-xs font-semibold text-white">
                                {item.match}%
                              </span>
                            </div>
                            <div className="h-2 overflow-hidden rounded-full bg-white/10">
                              <motion.div
                                initial={{ width: 0 }}
                                animate={{ width: `${item.match}%` }}
                                transition={{ duration: 0.9, ease: "easeOut" }}
                                className="h-full rounded-full bg-[linear-gradient(90deg,var(--accent),#f39b46)]"
                              />
                            </div>
                            <p className="mt-2 text-xs text-white/65">
                              Missing: {item.missing.slice(0, 3).join(", ") || "Almost nothing — you are ready to cook."}
                            </p>
                          </div>
                        ))}
                      </div>
                    </motion.div>

                    <motion.div whileHover={{ y: -6 }} className="w-full max-w-md rounded-[28px] border border-white/12 bg-black/28 p-4 backdrop-blur-2xl">
                      <div className="mb-3 flex items-center justify-between">
                        <p className="font-medium text-white">Live kitchen preview</p>
                        <span className="inline-flex items-center gap-2 rounded-full border border-white/12 bg-white/8 px-3 py-1 text-xs text-white/70">
                          <Video className="h-3.5 w-3.5" />
                          Tutorial surface
                        </span>
                      </div>
                      <div className="relative overflow-hidden rounded-[22px] border border-white/10">
                        <video
                          className="h-56 w-full object-cover"
                          src={tutorialVideo}
                          autoPlay
                          muted
                          loop
                          playsInline
                          poster="/images/hero-ricette.png"
                        />
                        <div className="absolute inset-0 bg-[linear-gradient(180deg,transparent,rgba(0,0,0,0.58))]" />
                        <div className="absolute bottom-4 left-4 right-4 flex items-center justify-between">
                          <div>
                            <p className="font-medium text-white">Cinematic prep mode</p>
                            <p className="text-xs text-white/70">Chef plating and finishing inspiration</p>
                          </div>
                          <button className="flex h-12 w-12 items-center justify-center rounded-full bg-white/14 backdrop-blur-xl">
                            <PlayCircle className="h-6 w-6 text-white" />
                          </button>
                        </div>
                      </div>
                    </motion.div>
                  </div>
                </div>
              </section>

              <section className="grid gap-6 xl:grid-cols-[1.05fr_0.95fr]">
                <div className={cn(panelClass, "space-y-6 p-6 md:p-8")}> 
                  <SectionHeading
                    eyebrow="AI Match Engine"
                    title="Instant recipe intelligence from your real pantry"
                    description="Enter ingredients you already own and Ricette ranks the best-fitting recipes by compatibility, then layers in substitutions, flavor pairings, side dishes, drinks, and dessert ideas."
                  />

                  {aiWarnings.length > 0 && (
                    <div className="grid gap-3">
                      {aiWarnings.map((warning) => (
                        <div key={warning.pair.join("-")} className="rounded-[22px] border border-[rgba(243,161,77,0.35)] bg-[rgba(243,161,77,0.08)] p-4">
                          <div className="flex items-start gap-3">
                            <X className="mt-0.5 h-5 w-5 text-[var(--accent-3)]" />
                            <div>
                              <p className="font-semibold">Ingredient warning: {warning.pair.join(" + ")}</p>
                              <p className="mt-1 text-sm text-[color:var(--muted)]">{warning.note}</p>
                              <p className="mt-2 text-sm text-white/85">Try this instead: {warning.fix}</p>
                            </div>
                          </div>
                        </div>
                      ))}
                    </div>
                  )}

                  {isSearching ? (
                    <div className="grid gap-4 md:grid-cols-2">
                      {[1, 2, 3, 4].map((card) => (
                        <div key={card} className="skeleton-shimmer h-52 rounded-[26px] border border-white/10 bg-white/6" />
                      ))}
                    </div>
                  ) : (
                    <div className="grid gap-4 lg:grid-cols-2">
                      {rankedRecipes.slice(0, 4).map((item) => (
                        <RecipeCard
                          key={item.recipe.id}
                          item={item}
                          saved={savedRecipes.includes(item.recipe.id)}
                          onSave={toggleSaveRecipe}
                          onOpen={openRecipe}
                          onCook={startCooking}
                        />
                      ))}
                    </div>
                  )}
                </div>

                <div className="space-y-6">
                  <div className={cn(panelClass, "p-6 md:p-8")}> 
                    <SectionHeading
                      eyebrow="Smart suggestions"
                      title="What Ricette AI would add next"
                      description="Beyond basic matching, Ricette identifies gaps, trade-offs, and finishing touches that make a dish feel complete."
                    />
                    <div className="mt-6 space-y-4">
                      <div className="rounded-[24px] border border-white/10 bg-white/5 p-5">
                        <p className="text-sm uppercase tracking-[0.24em] text-[color:var(--muted)]">Missing ingredients</p>
                        <div className="mt-3 flex flex-wrap gap-2">
                          {(rankedRecipes[0]?.missing ?? []).slice(0, 5).map((item) => (
                            <span key={item} className="rounded-full bg-white/10 px-3 py-2 text-xs">
                              {item}
                            </span>
                          ))}
                        </div>
                      </div>
                      <div className="rounded-[24px] border border-white/10 bg-white/5 p-5">
                        <p className="text-sm uppercase tracking-[0.24em] text-[color:var(--muted)]">Substitutes</p>
                        <div className="mt-3 space-y-2 text-sm text-[color:var(--muted)]">
                          {(rankedRecipes[0]?.substitutes ?? []).map((item) => (
                            <p key={item}>{item}</p>
                          ))}
                        </div>
                      </div>
                      <div className="rounded-[24px] border border-white/10 bg-white/5 p-5">
                        <p className="text-sm uppercase tracking-[0.24em] text-[color:var(--muted)]">Flavor pairing map</p>
                        <div className="mt-3 flex flex-wrap gap-2">
                          {(rankedRecipes[0]?.recipe.pairings ?? []).map((item) => (
                            <span key={item} className="rounded-full border border-white/10 bg-white/6 px-3 py-2 text-xs">
                              {item}
                            </span>
                          ))}
                        </div>
                      </div>
                      <div className="grid gap-4 md:grid-cols-3">
                        <div className="rounded-[24px] border border-white/10 bg-white/5 p-4">
                          <p className="text-xs uppercase tracking-[0.24em] text-[color:var(--muted)]">Side</p>
                          <p className="mt-3 font-medium">{rankedRecipes[0]?.recipe.sides[0]}</p>
                        </div>
                        <div className="rounded-[24px] border border-white/10 bg-white/5 p-4">
                          <p className="text-xs uppercase tracking-[0.24em] text-[color:var(--muted)]">Drink</p>
                          <p className="mt-3 font-medium">{rankedRecipes[0]?.recipe.drinkPairing}</p>
                        </div>
                        <div className="rounded-[24px] border border-white/10 bg-white/5 p-4">
                          <p className="text-xs uppercase tracking-[0.24em] text-[color:var(--muted)]">Dessert</p>
                          <p className="mt-3 font-medium">{rankedRecipes[0]?.recipe.dessertPairing}</p>
                        </div>
                      </div>
                    </div>
                  </div>

                  <div className={cn(panelClass, "p-6 md:p-8")}> 
                    <SectionHeading
                      eyebrow="Platform features"
                      title="Designed like a premium culinary operating system"
                      description="A high-end product surface built for discovery, cooking, personalization, and community — not just static recipes."
                    />
                    <div className="mt-6 grid gap-4 md:grid-cols-2">
                      {[
                        {
                          icon: Package,
                          title: "Smart pantry",
                          text: "Track ingredients you own and convert inventory into actionable meal suggestions.",
                        },
                        {
                          icon: ShoppingCart,
                          title: "Grocery automation",
                          text: "Generate shopping lists from selected meals and keep them synced to your plan.",
                        },
                        {
                          icon: AudioLines,
                          title: "Voice-first cooking",
                          text: "Use voice guidance, voice search, and large readable instructions while cooking.",
                        },
                        {
                          icon: Users,
                          title: "Food community",
                          text: "Share creator posts, photography, plating ideas, and save inspiration across the platform.",
                        },
                      ].map((feature) => {
                        const Icon = feature.icon;
                        return (
                          <motion.div whileHover={{ y: -4 }} key={feature.title} className="rounded-[24px] border border-white/10 bg-white/5 p-5">
                            <div className="flex h-12 w-12 items-center justify-center rounded-2xl bg-[linear-gradient(135deg,var(--accent),#f39b46)] text-white">
                              <Icon className="h-5 w-5" />
                            </div>
                            <p className="mt-4 text-lg font-semibold">{feature.title}</p>
                            <p className="mt-2 text-sm leading-7 text-[color:var(--muted)]">{feature.text}</p>
                          </motion.div>
                        );
                      })}
                    </div>
                  </div>
                </div>
              </section>

              <section className={cn(panelClass, "overflow-hidden p-6 md:p-8")}> 
                <SectionHeading
                  eyebrow="Ricette AI Generator"
                  title="Turn random ingredients into a chef-shaped recipe concept"
                  description="Generate full recipes with instructions, nutritional estimates, flavor profiles, substitutions, plating ideas, and finishing tips."
                  action={
                    <button onClick={generateRecipe} className={buttonPrimary}>
                      Generate recipe
                      <WandSparkles className="h-4 w-4" />
                    </button>
                  }
                />
                <div className="mt-6 grid gap-6 xl:grid-cols-[0.92fr_1.08fr]">
                  <div className="space-y-4">
                    <div className="rounded-[28px] border border-white/10 bg-white/5 p-4">
                      <label className="mb-3 block text-sm font-medium text-[color:var(--muted)]">
                        AI recipe input
                      </label>
                      <textarea
                        value={aiGeneratorInput}
                        onChange={(event) => setAiGeneratorInput(event.target.value)}
                        className="h-36 w-full rounded-[22px] border border-white/10 bg-black/20 p-4 text-sm outline-none placeholder:text-white/35 focus:border-white/20"
                        placeholder="Enter random ingredients..."
                      />
                    </div>
                    <div className="grid gap-4 md:grid-cols-2">
                      {[
                        { label: "Creative substitutions", value: generatedRecipe.substitutions.length },
                        { label: "Flavor dimensions", value: generatedRecipe.flavorProfile.length },
                        { label: "Generated steps", value: generatedRecipe.steps.length },
                        { label: "Estimated calories", value: generatedRecipe.nutrition.calories },
                      ].map((metric) => (
                        <div key={metric.label} className="rounded-[22px] border border-white/10 bg-white/5 p-4">
                          <p className="text-2xl font-semibold">{metric.value}</p>
                          <p className="mt-1 text-sm text-[color:var(--muted)]">{metric.label}</p>
                        </div>
                      ))}
                    </div>
                  </div>

                  {isGenerating ? (
                    <div className="skeleton-shimmer h-[32rem] rounded-[30px] border border-white/10 bg-white/6" />
                  ) : (
                    <div className="rounded-[30px] border border-white/10 bg-[linear-gradient(180deg,rgba(255,255,255,0.08),rgba(255,255,255,0.04))] p-6">
                      <div className="mb-6 flex items-start justify-between gap-4">
                        <div>
                          <p className="text-sm uppercase tracking-[0.28em] text-[color:var(--muted)]">{generatedRecipe.cuisine} AI concept</p>
                          <h3 className="font-display text-3xl md:text-4xl">{generatedRecipe.title}</h3>
                        </div>
                        <span className="rounded-full bg-[var(--accent)]/20 px-3 py-1 text-xs font-semibold text-white">
                          Generated now
                        </span>
                      </div>
                      <p className="text-sm leading-7 text-[color:var(--muted)]">{generatedRecipe.description}</p>
                      <div className="mt-6 grid gap-4 md:grid-cols-3">
                        <div className="rounded-[22px] border border-white/10 bg-black/15 p-4">
                          <p className="text-xs uppercase tracking-[0.2em] text-[color:var(--muted)]">Protein</p>
                          <p className="mt-3 text-2xl font-semibold">{generatedRecipe.nutrition.protein}g</p>
                        </div>
                        <div className="rounded-[22px] border border-white/10 bg-black/15 p-4">
                          <p className="text-xs uppercase tracking-[0.2em] text-[color:var(--muted)]">Carbs</p>
                          <p className="mt-3 text-2xl font-semibold">{generatedRecipe.nutrition.carbs}g</p>
                        </div>
                        <div className="rounded-[22px] border border-white/10 bg-black/15 p-4">
                          <p className="text-xs uppercase tracking-[0.2em] text-[color:var(--muted)]">Fat</p>
                          <p className="mt-3 text-2xl font-semibold">{generatedRecipe.nutrition.fat}g</p>
                        </div>
                      </div>
                      <div className="mt-6 grid gap-6 lg:grid-cols-2">
                        <div>
                          <p className="text-sm uppercase tracking-[0.24em] text-[color:var(--muted)]">Generated steps</p>
                          <div className="mt-3 space-y-3">
                            {generatedRecipe.steps.map((step, index) => (
                              <div key={step} className="rounded-[22px] border border-white/10 bg-white/5 p-4 text-sm leading-7 text-[color:var(--muted)]">
                                <p className="mb-2 font-semibold text-[var(--text)]">0{index + 1}</p>
                                {step}
                              </div>
                            ))}
                          </div>
                        </div>
                        <div className="space-y-4">
                          <div className="rounded-[22px] border border-white/10 bg-white/5 p-4">
                            <p className="text-sm uppercase tracking-[0.24em] text-[color:var(--muted)]">Flavor profile</p>
                            <div className="mt-3 flex flex-wrap gap-2">
                              {generatedRecipe.flavorProfile.map((item) => (
                                <span key={item} className="rounded-full bg-white/10 px-3 py-2 text-xs">
                                  {item}
                                </span>
                              ))}
                            </div>
                          </div>
                          <div className="rounded-[22px] border border-white/10 bg-white/5 p-4">
                            <p className="text-sm uppercase tracking-[0.24em] text-[color:var(--muted)]">Substitutions</p>
                            <div className="mt-3 space-y-2 text-sm text-[color:var(--muted)]">
                              {generatedRecipe.substitutions.map((item) => (
                                <p key={item}>{item}</p>
                              ))}
                            </div>
                          </div>
                          <div className="rounded-[22px] border border-white/10 bg-white/5 p-4">
                            <p className="text-sm uppercase tracking-[0.24em] text-[color:var(--muted)]">Plating suggestion</p>
                            <p className="mt-3 text-sm leading-7 text-[color:var(--muted)]">{generatedRecipe.plating}</p>
                          </div>
                          <div className="rounded-[22px] border border-white/10 bg-white/5 p-4">
                            <p className="text-sm uppercase tracking-[0.24em] text-[color:var(--muted)]">Cooking tips</p>
                            <div className="mt-3 space-y-2 text-sm text-[color:var(--muted)]">
                              {generatedRecipe.tips.map((item) => (
                                <p key={item}>• {item}</p>
                              ))}
                            </div>
                          </div>
                        </div>
                      </div>
                    </div>
                  )}
                </div>
              </section>

              <section className="grid gap-6 xl:grid-cols-[0.9fr_1.1fr]">
                <div className={cn(panelClass, "p-6 md:p-8")}> 
                  <SectionHeading
                    eyebrow="Loved by modern cooks"
                    title="The product feel users remember"
                    description="Ricette blends editorial aesthetics, startup polish, and practical kitchen intelligence into one seamless experience."
                  />
                  <div className="mt-6 space-y-4">
                    {testimonials.map((item) => (
                      <motion.div whileHover={{ x: 4 }} key={item.name} className="rounded-[24px] border border-white/10 bg-white/5 p-5">
                        <div className="mb-3 flex items-center gap-1 text-[var(--accent-3)]">
                          {Array.from({ length: 5 }).map((_, index) => (
                            <Star key={index} className="h-4 w-4 fill-current" />
                          ))}
                        </div>
                        <p className="text-sm leading-7 text-[color:var(--muted)]">“{item.quote}”</p>
                        <p className="mt-4 font-semibold">{item.name}</p>
                        <p className="text-xs uppercase tracking-[0.22em] text-[color:var(--muted)]">{item.role}</p>
                      </motion.div>
                    ))}
                  </div>
                </div>

                <div className={cn(panelClass, "p-6 md:p-8")}> 
                  <SectionHeading
                    eyebrow="FAQ"
                    title="Everything behind the experience"
                    description="Built to feel intuitive on the surface and thoughtfully detailed underneath."
                  />
                  <div className="mt-6 space-y-3">
                    {faqItems.map((item, index) => {
                      const open = faqOpen === index;
                      return (
                        <div key={item.question} className="rounded-[24px] border border-white/10 bg-white/5 p-4">
                          <button className="flex w-full items-center justify-between gap-4 text-left" onClick={() => setFaqOpen(open ? null : index)}>
                            <div>
                              <p className="font-semibold">{item.question}</p>
                            </div>
                            <motion.div animate={{ rotate: open ? 180 : 0 }}>
                              <ChevronDown className="h-5 w-5 text-[color:var(--muted)]" />
                            </motion.div>
                          </button>
                          <AnimatePresence>
                            {open && (
                              <motion.div
                                initial={{ height: 0, opacity: 0 }}
                                animate={{ height: "auto", opacity: 1 }}
                                exit={{ height: 0, opacity: 0 }}
                                className="overflow-hidden"
                              >
                                <p className="pt-4 text-sm leading-7 text-[color:var(--muted)]">{item.answer}</p>
                              </motion.div>
                            )}
                          </AnimatePresence>
                        </div>
                      );
                    })}
                  </div>
                </div>
              </section>

              <section className={cn(panelClass, "overflow-hidden p-6 md:p-8")}> 
                <div className="grid gap-6 xl:grid-cols-[1fr_0.72fr] xl:items-center">
                  <div>
                    <span className="inline-flex items-center gap-2 rounded-full border border-white/12 bg-white/5 px-3 py-1 text-xs font-semibold uppercase tracking-[0.24em] text-[color:var(--muted)]">
                      <MessageSquareText className="h-3.5 w-3.5 text-[var(--accent-3)]" />
                      Newsletter
                    </span>
                    <h2 className="mt-4 font-display text-4xl md:text-5xl">Stay in the orbit of better cooking.</h2>
                    <p className="mt-4 max-w-2xl text-sm leading-7 text-[color:var(--muted)]">
                      Weekly trending recipes, AI cooking insights, creator spotlights, and premium seasonal menus delivered to your inbox.
                    </p>
                  </div>
                  <div className="rounded-[28px] border border-white/10 bg-white/5 p-4">
                    <div className="flex flex-col gap-3 sm:flex-row">
                      <input
                        placeholder="Enter your email"
                        className="h-14 flex-1 rounded-2xl border border-white/10 bg-black/20 px-4 text-sm outline-none placeholder:text-white/35 focus:border-white/20"
                      />
                      <button className={cn(buttonPrimary, "h-14 px-6")}>Join Ricette</button>
                    </div>
                    <p className="mt-3 text-xs text-[color:var(--muted)]">No spam. Just exceptional food ideas, product updates, and startup-grade inspiration.</p>
                  </div>
                </div>
              </section>
            </PageShell>
          )}

          {activePage === "discover" && (
            <PageShell key="discover">
              <section className={cn(panelClass, "overflow-hidden p-6 md:p-8")}> 
                <div className="grid gap-6 xl:grid-cols-[1.05fr_0.95fr] xl:items-center">
                  <div>
                    <span className="inline-flex items-center gap-2 rounded-full border border-white/12 bg-white/5 px-3 py-1 text-xs font-semibold uppercase tracking-[0.24em] text-[color:var(--muted)]">
                      <Compass className="h-3.5 w-3.5 text-[var(--accent-3)]" />
                      Discover recipes
                    </span>
                    <h1 className="mt-4 font-display text-4xl md:text-6xl">Curated discovery, intelligent filters, and premium recipe browsing.</h1>
                    <p className="mt-4 max-w-2xl text-sm leading-7 text-[color:var(--muted)]">
                      Browse trending dishes, blend advanced filter combinations, and surface recipes matched to pantry ingredients, lifestyle goals, and the mood you want to cook in.
                    </p>
                  </div>
                  <div className="grid gap-4 sm:grid-cols-3">
                    {[
                      { label: "Trending today", value: 24 },
                      { label: "AI-matched picks", value: discoveredRecipes.length },
                      { label: "Saved by members", value: 387 },
                    ].map((metric) => (
                      <div key={metric.label} className="rounded-[24px] border border-white/10 bg-white/5 p-5">
                        <p className="text-3xl font-semibold">{metric.value}</p>
                        <p className="mt-2 text-sm text-[color:var(--muted)]">{metric.label}</p>
                      </div>
                    ))}
                  </div>
                </div>
              </section>

              <section className="grid gap-6 xl:grid-cols-[0.8fr_1.2fr]">
                <div className={cn(panelClass, "h-fit p-6 md:sticky md:top-28")}> 
                  <div className="mb-6 flex items-center gap-3">
                    <Settings2 className="h-5 w-5 text-[var(--accent-3)]" />
                    <h2 className="text-xl font-semibold">Advanced filters</h2>
                  </div>
                  <div className="space-y-4">
                    <div className="relative">
                      <Search className="pointer-events-none absolute left-4 top-1/2 h-4 w-4 -translate-y-1/2 text-[color:var(--muted)]" />
                      <input
                        value={discoverSearch}
                        onChange={(event) => setDiscoverSearch(event.target.value)}
                        placeholder="Search title, cuisine, diets..."
                        className="h-12 w-full rounded-2xl border border-white/10 bg-white/5 pl-11 pr-4 text-sm outline-none placeholder:text-[color:var(--muted)] focus:border-white/20"
                      />
                    </div>
                    <FilterSelect label="Diet" value={dietFilter} onChange={setDietFilter} options={DIETS} />
                    <FilterSelect label="Cuisine" value={cuisineFilter} onChange={setCuisineFilter} options={CUISINES} />
                    <FilterSelect label="Cooking time" value={timeFilter} onChange={setTimeFilter} options={TIME_FILTERS} />
                    <FilterSelect label="Calories" value={calorieFilter} onChange={setCalorieFilter} options={CALORIE_FILTERS} />
                    <FilterSelect label="Budget" value={budgetFilter} onChange={setBudgetFilter} options={BUDGET_FILTERS} />
                    <FilterSelect label="Spice" value={spiceFilter} onChange={setSpiceFilter} options={SPICE_FILTERS} />
                    <FilterSelect label="Difficulty" value={difficultyFilter} onChange={setDifficultyFilter} options={DIFFICULTY_FILTERS} />

                    <div className="grid gap-3 sm:grid-cols-2">
                      <ToggleCard
                        title="Family meals"
                        active={familyOnly}
                        onClick={() => setFamilyOnly((current) => !current)}
                      />
                      <ToggleCard
                        title="High protein"
                        active={highProteinOnly}
                        onClick={() => setHighProteinOnly((current) => !current)}
                      />
                    </div>
                  </div>
                </div>

                <div className="space-y-6">
                  <div className={cn(panelClass, "p-6")}> 
                    <div className="mb-4 flex flex-wrap items-center gap-3">
                      {[
                        "Trending now",
                        "Editor picks",
                        "Fast dinners",
                        "Luxury comfort",
                        "Pantry rescue",
                      ].map((tag) => (
                        <button key={tag} className="rounded-full border border-white/10 bg-white/5 px-3 py-2 text-xs transition hover:bg-white/10">
                          {tag}
                        </button>
                      ))}
                    </div>
                    <div className="grid gap-4 md:grid-cols-2 xl:grid-cols-3">
                      {isSearching
                        ? [1, 2, 3, 4, 5, 6].map((item) => (
                            <div key={item} className="skeleton-shimmer h-72 rounded-[26px] border border-white/10 bg-white/6" />
                          ))
                        : discoveredRecipes.map((item) => (
                            <RecipeCard
                              key={item.recipe.id}
                              item={item}
                              saved={savedRecipes.includes(item.recipe.id)}
                              onSave={toggleSaveRecipe}
                              onOpen={openRecipe}
                              onCook={startCooking}
                            />
                          ))}
                    </div>
                    {!isSearching && discoveredRecipes.length === 0 && (
                      <div className="rounded-[24px] border border-white/10 bg-white/5 p-10 text-center">
                        <p className="text-lg font-semibold">No recipes matched that combination.</p>
                        <p className="mt-2 text-sm text-[color:var(--muted)]">Try relaxing one or two filters or updating your pantry ingredients.</p>
                      </div>
                    )}
                  </div>

                  <div className="grid gap-6 lg:grid-cols-3">
                    {rankedRecipes.slice(0, 3).map((item, index) => (
                      <motion.button
                        whileHover={{ y: -4 }}
                        key={item.recipe.id}
                        onClick={() => openRecipe(item.recipe.id)}
                        className={cn(panelClass, "p-5 text-left")}
                      >
                        <p className="text-xs uppercase tracking-[0.22em] text-[color:var(--muted)]">0{index + 1} recommended</p>
                        <p className="mt-3 text-xl font-semibold">{item.recipe.title}</p>
                        <p className="mt-2 text-sm leading-7 text-[color:var(--muted)]">{item.recipe.description}</p>
                        <div className="mt-4 flex items-center justify-between text-sm">
                          <span>{item.match}% compatible</span>
                          <ArrowRight className="h-4 w-4" />
                        </div>
                      </motion.button>
                    ))}
                  </div>
                </div>
              </section>
            </PageShell>
          )}

          {activePage === "recipe" && (
            <PageShell key="recipe">
              <section className="relative overflow-hidden rounded-[40px] border border-white/10 bg-black text-white shadow-[0_24px_100px_rgba(0,0,0,0.4)]">
                <div className="absolute inset-0 bg-cover bg-center" style={{ backgroundImage: `url(${selectedRecipe.image})` }} />
                <div className="absolute inset-0 bg-[linear-gradient(135deg,rgba(7,5,5,0.82),rgba(7,5,5,0.36),rgba(7,5,5,0.9))]" />
                <div className="relative grid gap-6 p-6 md:p-10 xl:grid-cols-[1.1fr_0.9fr] xl:p-14">
                  <div className="space-y-6">
                    <div className="flex flex-wrap gap-2">
                      <span className="rounded-full border border-white/12 bg-white/8 px-3 py-2 text-xs uppercase tracking-[0.24em] text-white/80">
                        {selectedRecipe.cuisine}
                      </span>
                      <span className="rounded-full border border-white/12 bg-white/8 px-3 py-2 text-xs uppercase tracking-[0.24em] text-white/80">
                        {selectedRecipe.difficulty}
                      </span>
                      <span className="rounded-full border border-white/12 bg-white/8 px-3 py-2 text-xs uppercase tracking-[0.24em] text-white/80">
                        {selectedRanked?.match ?? selectedRecipe.trending}% match
                      </span>
                    </div>
                    <div>
                      <h1 className="font-display text-4xl md:text-6xl">{selectedRecipe.title}</h1>
                      <p className="mt-4 max-w-2xl text-sm leading-7 text-white/72 md:text-base">{selectedRecipe.description}</p>
                    </div>
                    <div className="flex flex-wrap gap-3 text-sm text-white/78">
                      <span className="inline-flex items-center gap-2 rounded-full bg-white/8 px-4 py-2"><Clock3 className="h-4 w-4" />{selectedRecipe.time} mins</span>
                      <span className="inline-flex items-center gap-2 rounded-full bg-white/8 px-4 py-2"><Gauge className="h-4 w-4" />{selectedRecipe.calories} kcal</span>
                      <span className="inline-flex items-center gap-2 rounded-full bg-white/8 px-4 py-2"><Flame className="h-4 w-4" />{selectedRecipe.spice}</span>
                      <span className="inline-flex items-center gap-2 rounded-full bg-white/8 px-4 py-2"><Star className="h-4 w-4 fill-current" />{selectedRecipe.rating} · {selectedRecipe.reviewsCount} reviews</span>
                    </div>
                    <div className="flex flex-wrap gap-3">
                      <button onClick={() => startCooking(selectedRecipe.id)} className={buttonPrimary}>
                        Start Cooking Mode
                        <TimerReset className="h-4 w-4" />
                      </button>
                      <button onClick={() => toggleSaveRecipe(selectedRecipe.id)} className={cn(buttonSecondary, "text-white")}> 
                        <Bookmark className={cn("h-4 w-4", savedRecipes.includes(selectedRecipe.id) && "fill-current")} />
                        {savedRecipes.includes(selectedRecipe.id) ? "Saved" : "Save recipe"}
                      </button>
                    </div>
                  </div>

                  <div className="grid gap-4 sm:grid-cols-2 xl:grid-cols-1">
                    <div className="rounded-[28px] border border-white/12 bg-white/10 p-5 backdrop-blur-2xl">
                      <p className="text-sm uppercase tracking-[0.24em] text-white/70">Serving size</p>
                      <div className="mt-4 flex gap-3">
                        {[1, 2, 4].map((multiplier) => (
                          <button
                            key={multiplier}
                            onClick={() => setServingMultiplier(multiplier)}
                            className={cn(
                              "rounded-full px-4 py-2 text-sm transition",
                              servingMultiplier === multiplier ? "bg-white text-black" : "bg-white/10 text-white/78 hover:bg-white/18",
                            )}
                          >
                            ×{multiplier}
                          </button>
                        ))}
                      </div>
                      <p className="mt-4 text-sm text-white/72">Base recipe serves {selectedRecipe.servings}. Quantities below update visually for your selected scale.</p>
                    </div>
                    <div className="rounded-[28px] border border-white/12 bg-white/10 p-5 backdrop-blur-2xl">
                      <p className="text-sm uppercase tracking-[0.24em] text-white/70">Chef pairings</p>
                      <div className="mt-4 flex flex-wrap gap-2">
                        {selectedRecipe.pairings.map((item) => (
                          <span key={item} className="rounded-full bg-white/10 px-3 py-2 text-xs text-white/85">
                            {item}
                          </span>
                        ))}
                      </div>
                      <div className="mt-5 space-y-2 text-sm text-white/72">
                        <p>Side: {selectedRecipe.sides.join(", ")}</p>
                        <p>Drink: {selectedRecipe.drinkPairing}</p>
                        <p>Dessert: {selectedRecipe.dessertPairing}</p>
                      </div>
                    </div>
                  </div>
                </div>
              </section>

              <section className="grid gap-6 xl:grid-cols-[0.88fr_1.12fr]">
                <div className="space-y-6">
                  <div className={cn(panelClass, "p-6 md:p-8")}> 
                    <div className="flex items-center justify-between gap-4">
                      <div>
                        <p className="text-sm uppercase tracking-[0.24em] text-[color:var(--muted)]">Ingredients checklist</p>
                        <h2 className="mt-2 font-display text-3xl">Everything you need</h2>
                      </div>
                      <span className="rounded-full border border-white/10 bg-white/5 px-3 py-2 text-xs text-[color:var(--muted)]">
                        {Object.values(ingredientChecks).filter(Boolean).length}/{selectedRecipe.ingredients.length} ready
                      </span>
                    </div>
                    <div className="mt-6 space-y-3">
                      {selectedRecipe.ingredients.map((ingredient) => {
                        const key = `${selectedRecipe.id}-${ingredient.item}`;
                        const checked = ingredientChecks[key] ?? false;
                        return (
                          <button
                            key={ingredient.item}
                            onClick={() => setIngredientChecks((current) => ({ ...current, [key]: !checked }))}
                            className={cn(
                              "flex w-full items-center justify-between gap-3 rounded-[22px] border px-4 py-4 text-left transition",
                              checked
                                ? "border-[rgba(125,143,86,0.38)] bg-[rgba(125,143,86,0.12)]"
                                : "border-white/10 bg-white/5 hover:bg-white/8",
                            )}
                          >
                            <div className="flex items-center gap-3">
                              <div className={cn("flex h-10 w-10 items-center justify-center rounded-2xl", checked ? "bg-[var(--accent-2)] text-white" : "bg-white/8 text-[color:var(--muted)]")}>
                                {checked ? <Check className="h-4 w-4" /> : <UtensilsCrossed className="h-4 w-4" />}
                              </div>
                              <div>
                                <p className="font-medium">{ingredient.item}</p>
                                <p className="text-sm text-[color:var(--muted)]">
                                  {formatQty(ingredient.qty * servingMultiplier)} {ingredient.unit} {ingredient.optional ? "· optional" : ""}
                                </p>
                              </div>
                            </div>
                            {selectedRecipe.substitutions[ingredient.item] && (
                              <span className="hidden rounded-full bg-white/8 px-3 py-1 text-xs text-[color:var(--muted)] md:inline-flex">
                                Swap: {selectedRecipe.substitutions[ingredient.item]}
                              </span>
                            )}
                          </button>
                        );
                      })}
                    </div>
                  </div>

                  <div className={cn(panelClass, "p-6 md:p-8")}> 
                    <p className="text-sm uppercase tracking-[0.24em] text-[color:var(--muted)]">Nutrition facts</p>
                    <div className="mt-4 grid gap-4 sm:grid-cols-3">
                      {[
                        { label: "Protein", value: `${selectedRecipe.nutrition.protein * servingMultiplier}g`, icon: Salad },
                        { label: "Carbs", value: `${selectedRecipe.nutrition.carbs * servingMultiplier}g`, icon: Soup },
                        { label: "Fat", value: `${selectedRecipe.nutrition.fat * servingMultiplier}g`, icon: Gauge },
                      ].map((item) => {
                        const Icon = item.icon;
                        return (
                          <div key={item.label} className="rounded-[22px] border border-white/10 bg-white/5 p-4">
                            <div className="flex h-11 w-11 items-center justify-center rounded-2xl bg-white/10">
                              <Icon className="h-5 w-5 text-[var(--accent-3)]" />
                            </div>
                            <p className="mt-4 text-2xl font-semibold">{item.value}</p>
                            <p className="text-sm text-[color:var(--muted)]">{item.label}</p>
                          </div>
                        );
                      })}
                    </div>
                  </div>
                </div>

                <div className="space-y-6">
                  <div className={cn(panelClass, "p-6 md:p-8")}> 
                    <div className="flex items-center justify-between gap-3">
                      <div>
                        <p className="text-sm uppercase tracking-[0.24em] text-[color:var(--muted)]">Step-by-step cooking</p>
                        <h2 className="mt-2 font-display text-3xl">Guided instructions</h2>
                      </div>
                      <button onClick={() => startCooking(selectedRecipe.id)} className={buttonSecondary}>
                        Open immersive mode
                      </button>
                    </div>
                    <div className="mt-6 space-y-4">
                      {selectedRecipe.steps.map((step, index) => (
                        <motion.div whileHover={{ y: -2 }} key={step.title} className="rounded-[24px] border border-white/10 bg-white/5 p-5">
                          <div className="flex flex-col gap-4 md:flex-row md:items-start md:justify-between">
                            <div className="flex gap-4">
                              <div className="flex h-12 w-12 items-center justify-center rounded-2xl bg-white/10 text-sm font-semibold text-[var(--accent-3)]">
                                0{index + 1}
                              </div>
                              <div>
                                <p className="text-lg font-semibold">{step.title}</p>
                                <p className="mt-2 text-sm leading-7 text-[color:var(--muted)]">{step.detail}</p>
                              </div>
                            </div>
                            <button onClick={() => setTimerSeconds(step.minutes * 60)} className={cn(buttonSecondary, "shrink-0")}> 
                              <Clock3 className="h-4 w-4" />
                              {step.minutes} min timer
                            </button>
                          </div>
                        </motion.div>
                      ))}
                    </div>
                  </div>

                  <div className="grid gap-6 lg:grid-cols-[1.05fr_0.95fr]">
                    <div className={cn(panelClass, "overflow-hidden p-4")}> 
                      <div className="relative overflow-hidden rounded-[24px] border border-white/10">
                        <video
                          className="h-full min-h-80 w-full object-cover"
                          src={selectedRecipe.tutorialVideo}
                          poster={selectedRecipe.image}
                          controls
                          loop
                          muted
                          playsInline
                        />
                        <div className="pointer-events-none absolute left-4 top-4 rounded-full border border-white/12 bg-black/35 px-3 py-1 text-xs uppercase tracking-[0.24em] text-white/80 backdrop-blur-xl">
                          Tutorial video
                        </div>
                      </div>
                    </div>
                    <div className={cn(panelClass, "p-6")}> 
                      <p className="text-sm uppercase tracking-[0.24em] text-[color:var(--muted)]">Chef tips & reviews</p>
                      <div className="mt-4 space-y-4">
                        {selectedRecipe.chefTips.map((tip) => (
                          <div key={tip} className="rounded-[22px] border border-white/10 bg-white/5 p-4 text-sm leading-7 text-[color:var(--muted)]">
                            <p className="font-medium text-[var(--text)]">Chef note</p>
                            <p className="mt-2">{tip}</p>
                          </div>
                        ))}
                      </div>
                      <div className="mt-6 space-y-4">
                        {selectedRecipe.reviews.map((review) => (
                          <div key={review.name} className="rounded-[22px] border border-white/10 bg-white/5 p-4">
                            <div className="mb-2 flex items-center gap-1 text-[var(--accent-3)]">
                              {Array.from({ length: review.rating }).map((_, index) => (
                                <Star key={index} className="h-4 w-4 fill-current" />
                              ))}
                            </div>
                            <p className="text-sm leading-7 text-[color:var(--muted)]">“{review.comment}”</p>
                            <p className="mt-3 font-medium">{review.name}</p>
                            <p className="text-xs uppercase tracking-[0.2em] text-[color:var(--muted)]">{review.role}</p>
                          </div>
                        ))}
                      </div>
                    </div>
                  </div>
                </div>
              </section>
            </PageShell>
          )}

          {activePage === "cooking" && (
            <PageShell key="cooking">
              <section className="relative overflow-hidden rounded-[40px] border border-white/10 bg-[#080606] p-6 text-white shadow-[0_26px_120px_rgba(0,0,0,0.45)] md:p-8 xl:p-10">
                <div className="absolute inset-0 bg-[radial-gradient(circle_at_top_left,_rgba(215,75,57,0.18),_transparent_26%),radial-gradient(circle_at_bottom_right,_rgba(125,143,86,0.12),_transparent_24%)]" />
                <div className="relative space-y-8">
                  <div className="flex flex-col gap-4 lg:flex-row lg:items-center lg:justify-between">
                    <div>
                      <p className="text-sm uppercase tracking-[0.28em] text-white/55">Immersive cooking mode</p>
                      <h1 className="mt-2 font-display text-4xl md:text-5xl">{selectedRecipe.title}</h1>
                    </div>
                    <div className="flex flex-wrap gap-3">
                      <button onClick={() => setActivePage("recipe")} className={buttonSecondary}>
                        Back to recipe
                      </button>
                      <button onClick={() => setVoiceGuidance((current) => !current)} className={cn(buttonSecondary, voiceGuidance && "bg-white/14")}> 
                        <AudioLines className="h-4 w-4" />
                        {voiceGuidance ? "Voice on" : "Voice guidance"}
                      </button>
                      <button onClick={() => setAutoScroll((current) => !current)} className={cn(buttonSecondary, autoScroll && "bg-white/14")}>
                        Auto-scroll {autoScroll ? "on" : "off"}
                      </button>
                    </div>
                  </div>

                  <div className="h-2 overflow-hidden rounded-full bg-white/8">
                    <motion.div
                      animate={{ width: `${((cookStepIndex + 1) / selectedRecipe.steps.length) * 100}%` }}
                      className="h-full rounded-full bg-[linear-gradient(90deg,var(--accent),#f39b46)]"
                    />
                  </div>

                  <div className="grid gap-6 xl:grid-cols-[0.75fr_1.25fr]">
                    <div className="space-y-4">
                      {selectedRecipe.steps.map((step, index) => {
                        const active = index === cookStepIndex;
                        return (
                          <button
                            key={step.title}
                            onClick={() => setCookStepIndex(index)}
                            className={cn(
                              "w-full rounded-[24px] border p-4 text-left transition",
                              active ? "border-white/18 bg-white/12" : "border-white/8 bg-white/5 hover:bg-white/8",
                            )}
                          >
                            <div className="flex items-center justify-between gap-4">
                              <div>
                                <p className="text-xs uppercase tracking-[0.24em] text-white/50">Step 0{index + 1}</p>
                                <p className="mt-2 font-semibold text-white">{step.title}</p>
                              </div>
                              <span className="rounded-full bg-white/8 px-3 py-1 text-xs text-white/70">{step.minutes} min</span>
                            </div>
                          </button>
                        );
                      })}
                    </div>

                    <div className="rounded-[30px] border border-white/10 bg-white/6 p-6 backdrop-blur-2xl md:p-8">
                      <div className="mb-5 flex flex-wrap items-center justify-between gap-4">
                        <div>
                          <p className="text-sm uppercase tracking-[0.24em] text-white/55">Current step</p>
                          <h2 className="mt-2 font-display text-3xl md:text-4xl">{currentCookingStep.title}</h2>
                        </div>
                        <div className="rounded-full border border-white/10 bg-black/20 px-4 py-2 text-sm text-white/75">
                          {timerSeconds != null ? `Timer ${formatTime(timerSeconds)}` : `${currentCookingStep.minutes} min target`}
                        </div>
                      </div>
                      <p className="text-lg leading-9 text-white/80">{currentCookingStep.detail}</p>

                      <div className="mt-8 grid gap-4 md:grid-cols-3">
                        <div className="rounded-[22px] border border-white/10 bg-black/18 p-4">
                          <p className="text-xs uppercase tracking-[0.2em] text-white/50">Voice cue</p>
                          <p className="mt-3 text-sm text-white/80">{voiceGuidance ? "Voice guidance is active for each step." : "Enable voice for hands-free prompts."}</p>
                        </div>
                        <div className="rounded-[22px] border border-white/10 bg-black/18 p-4">
                          <p className="text-xs uppercase tracking-[0.2em] text-white/50">Pan focus</p>
                          <p className="mt-3 text-sm text-white/80">Keep heat controlled and taste at the end of this step.</p>
                        </div>
                        <div className="rounded-[22px] border border-white/10 bg-black/18 p-4">
                          <p className="text-xs uppercase tracking-[0.2em] text-white/50">Best next move</p>
                          <p className="mt-3 text-sm text-white/80">Prepare the following ingredients before you advance for a smoother flow.</p>
                        </div>
                      </div>

                      <div className="mt-8 flex flex-wrap gap-3">
                        <button
                          onClick={() => setCookStepIndex((current) => Math.max(0, current - 1))}
                          className={buttonSecondary}
                        >
                          <ChevronLeft className="h-4 w-4" />
                          Previous
                        </button>
                        <button onClick={() => setTimerSeconds(currentCookingStep.minutes * 60)} className={buttonPrimary}>
                          <Clock3 className="h-4 w-4" />
                          Start timer
                        </button>
                        <button
                          onClick={() => setCookStepIndex((current) => Math.min(selectedRecipe.steps.length - 1, current + 1))}
                          className={buttonSecondary}
                        >
                          Next
                          <ChevronRight className="h-4 w-4" />
                        </button>
                      </div>
                    </div>
                  </div>
                </div>
              </section>
            </PageShell>
          )}

          {activePage === "community" && (
            <PageShell key="community">
              <section className={cn(panelClass, "p-6 md:p-8")}> 
                <div className="grid gap-6 xl:grid-cols-[1fr_0.78fr] xl:items-center">
                  <div>
                    <span className="inline-flex items-center gap-2 rounded-full border border-white/12 bg-white/5 px-3 py-1 text-xs font-semibold uppercase tracking-[0.24em] text-[color:var(--muted)]">
                      <Users className="h-3.5 w-3.5 text-[var(--accent-3)]" />
                      Community
                    </span>
                    <h1 className="mt-4 font-display text-4xl md:text-6xl">Share food stories, plating, and inspiration with a premium cooking community.</h1>
                    <p className="mt-4 max-w-2xl text-sm leading-7 text-[color:var(--muted)]">
                      Follow creators, upload recipe ideas, post kitchen photography, and discover how real people transform pantry ingredients into stunning meals.
                    </p>
                  </div>
                  <div className="grid gap-4 sm:grid-cols-3">
                    {[
                      { label: "Active creators", value: 124 },
                      { label: "Posts today", value: 812 },
                      { label: "Average saves", value: 68 },
                    ].map((metric) => (
                      <div key={metric.label} className="rounded-[24px] border border-white/10 bg-white/5 p-5">
                        <p className="text-3xl font-semibold">{metric.value}</p>
                        <p className="mt-2 text-sm text-[color:var(--muted)]">{metric.label}</p>
                      </div>
                    ))}
                  </div>
                </div>
              </section>

              <section className="grid gap-6 xl:grid-cols-[0.9fr_1.1fr]">
                <div className="space-y-6">
                  <div className={cn(panelClass, "p-6")}> 
                    <form onSubmit={addCommunityPost} className="space-y-4">
                      <div className="flex items-center gap-3">
                        <div className="flex h-12 w-12 items-center justify-center rounded-2xl bg-[linear-gradient(135deg,var(--accent),#f39b46)] text-white">
                          <ChefHat className="h-5 w-5" />
                        </div>
                        <div>
                          <p className="font-semibold">Share a recipe moment</p>
                          <p className="text-sm text-[color:var(--muted)]">Upload a caption for your latest kitchen win.</p>
                        </div>
                      </div>
                      <textarea
                        value={postComposer}
                        onChange={(event) => setPostComposer(event.target.value)}
                        placeholder="Describe your dish, your plating, or the trick that made it special..."
                        className="h-36 w-full rounded-[24px] border border-white/10 bg-white/5 p-4 text-sm outline-none placeholder:text-[color:var(--muted)] focus:border-white/20"
                      />
                      <button className={buttonPrimary} type="submit">
                        <Plus className="h-4 w-4" />
                        Publish post
                      </button>
                    </form>
                  </div>

                  <div className={cn(panelClass, "p-6")}> 
                    <p className="text-sm uppercase tracking-[0.24em] text-[color:var(--muted)]">Top creators</p>
                    <div className="mt-4 space-y-4">
                      {communityPosts.slice(0, 3).map((post) => (
                        <div key={post.id} className="flex items-center justify-between gap-4 rounded-[22px] border border-white/10 bg-white/5 p-4">
                          <div>
                            <p className="font-semibold">{post.name}</p>
                            <p className="text-sm text-[color:var(--muted)]">{post.role} · {post.followers} followers</p>
                          </div>
                          <button className={buttonSecondary}>Follow</button>
                        </div>
                      ))}
                    </div>
                  </div>
                </div>

                <div className="space-y-6">
                  {communityPosts.map((post) => (
                    <motion.div whileHover={{ y: -4 }} key={post.id} className={cn(panelClass, "overflow-hidden p-4")}> 
                      <div className="overflow-hidden rounded-[24px] border border-white/10">
                        <img src={post.image} alt={post.caption} className="h-72 w-full object-cover" />
                      </div>
                      <div className="p-3">
                        <div className="flex items-start justify-between gap-4">
                          <div>
                            <p className="font-semibold">{post.name}</p>
                            <p className="text-sm text-[color:var(--muted)]">{post.handle} · {post.role}</p>
                          </div>
                          <button className={buttonSecondary}>Profile</button>
                        </div>
                        <p className="mt-4 text-sm leading-7 text-[color:var(--muted)]">{post.caption}</p>
                        <div className="mt-5 flex flex-wrap gap-3">
                          <button onClick={() => toggleLikePost(post.id)} className={cn(buttonSecondary, post.liked && "bg-white/12")}> 
                            <Heart className={cn("h-4 w-4", post.liked && "fill-current text-[var(--accent)]")} />
                            {post.likes}
                          </button>
                          <button className={buttonSecondary}>
                            <MessageSquareText className="h-4 w-4" />
                            {post.comments}
                          </button>
                          <button className={buttonSecondary}>
                            <Bookmark className="h-4 w-4" />
                            Save idea
                          </button>
                        </div>
                      </div>
                    </motion.div>
                  ))}
                </div>
              </section>
            </PageShell>
          )}

          {activePage === "dashboard" && (
            <PageShell key="dashboard">
              <section className={cn(panelClass, "p-6 md:p-8")}> 
                <div className="grid gap-6 xl:grid-cols-[1fr_0.9fr] xl:items-center">
                  <div>
                    <span className="inline-flex items-center gap-2 rounded-full border border-white/12 bg-white/5 px-3 py-1 text-xs font-semibold uppercase tracking-[0.24em] text-[color:var(--muted)]">
                      <LayoutGrid className="h-3.5 w-3.5 text-[var(--accent-3)]" />
                      Personal dashboard
                    </span>
                    <h1 className="mt-4 font-display text-4xl md:text-6xl">Your saved recipes, pantry intelligence, meal plan, and grocery automation.</h1>
                    <p className="mt-4 max-w-2xl text-sm leading-7 text-[color:var(--muted)]">
                      A personalized cockpit for repeat cooking: track ingredients, save favorites, generate shopping lists, plan the week, and receive AI-powered suggestions tailored to your habits.
                    </p>
                  </div>
                  <div className="grid gap-4 sm:grid-cols-2">
                    {[
                      { label: "Saved recipes", value: savedRecipes.length },
                      { label: "Pantry items", value: pantryItems.length },
                      { label: "Weekly meals", value: weekPlan.filter((day) => day.meal !== "Chef's night off").length },
                      { label: "AI suggestions", value: personalizedSuggestions.length },
                    ].map((metric) => (
                      <div key={metric.label} className="rounded-[24px] border border-white/10 bg-white/5 p-5">
                        <p className="text-3xl font-semibold">{metric.value}</p>
                        <p className="mt-2 text-sm text-[color:var(--muted)]">{metric.label}</p>
                      </div>
                    ))}
                  </div>
                </div>
              </section>

              <section className="grid gap-6 xl:grid-cols-[0.88fr_1.12fr]">
                <div className="space-y-6">
                  <div className={cn(panelClass, "p-6")}> 
                    <div className="mb-5 flex items-center gap-3">
                      <Package className="h-5 w-5 text-[var(--accent-3)]" />
                      <h2 className="text-xl font-semibold">Smart pantry management</h2>
                    </div>
                    <form onSubmit={addPantryItem} className="flex flex-col gap-3 sm:flex-row">
                      <input
                        value={pantryField}
                        onChange={(event) => setPantryField(event.target.value)}
                        placeholder="Add ingredients you own"
                        className="h-12 flex-1 rounded-2xl border border-white/10 bg-white/5 px-4 text-sm outline-none placeholder:text-[color:var(--muted)] focus:border-white/20"
                      />
                      <button type="submit" className={buttonPrimary}>
                        Add pantry items
                      </button>
                    </form>
                    <div className="mt-5 flex flex-wrap gap-2">
                      {pantryItems.map((item) => (
                        <span key={item} className="inline-flex items-center gap-2 rounded-full border border-white/10 bg-white/5 px-3 py-2 text-xs">
                          {item}
                          <button onClick={() => removePantryItem(item)} className="text-[color:var(--muted)] transition hover:text-[var(--text)]">
                            <X className="h-3.5 w-3.5" />
                          </button>
                        </span>
                      ))}
                    </div>
                  </div>

                  <div className={cn(panelClass, "p-6")}> 
                    <div className="mb-4 flex items-center gap-3">
                      <ShoppingCart className="h-5 w-5 text-[var(--accent-3)]" />
                      <h2 className="text-xl font-semibold">Grocery list generator</h2>
                    </div>
                    <div className="space-y-3">
                      {selectedRecipe.ingredients.map((ingredient) => {
                        const checked = groceryChecks[ingredient.item] ?? false;
                        return (
                          <button
                            key={ingredient.item}
                            onClick={() => setGroceryChecks((current) => ({ ...current, [ingredient.item]: !checked }))}
                            className={cn(
                              "flex w-full items-center justify-between rounded-[20px] border px-4 py-3 text-left transition",
                              checked ? "border-[rgba(125,143,86,0.36)] bg-[rgba(125,143,86,0.12)]" : "border-white/10 bg-white/5 hover:bg-white/8",
                            )}
                          >
                            <span>{ingredient.item}</span>
                            <span className="text-xs text-[color:var(--muted)]">{checked ? "Added" : "Need to buy"}</span>
                          </button>
                        );
                      })}
                    </div>
                  </div>
                </div>

                <div className="space-y-6">
                  <div className={cn(panelClass, "p-6")}> 
                    <div className="mb-5 flex items-center justify-between gap-3">
                      <div>
                        <p className="text-sm uppercase tracking-[0.24em] text-[color:var(--muted)]">Saved recipes</p>
                        <h2 className="mt-2 font-display text-3xl">Your favorites</h2>
                      </div>
                      <button onClick={() => setActivePage("discover")} className={buttonSecondary}>
                        Explore more
                      </button>
                    </div>
                    <div className="grid gap-4 md:grid-cols-2">
                      {savedRecipeObjects.map((recipe) => {
                        const rank = rankedRecipes.find((item) => item.recipe.id === recipe.id) ?? {
                          recipe,
                          matched: [],
                          missing: [],
                          match: recipe.trending,
                          substitutes: [],
                        };
                        return (
                          <RecipeCard
                            key={recipe.id}
                            item={rank}
                            saved
                            onSave={toggleSaveRecipe}
                            onOpen={openRecipe}
                            onCook={startCooking}
                          />
                        );
                      })}
                    </div>
                  </div>

                  <div className="grid gap-6 lg:grid-cols-[0.9fr_1.1fr]">
                    <div className={cn(panelClass, "p-6")}> 
                      <div className="mb-4 flex items-center gap-3">
                        <CalendarDays className="h-5 w-5 text-[var(--accent-3)]" />
                        <h2 className="text-xl font-semibold">Weekly meal planner</h2>
                      </div>
                      <div className="space-y-3">
                        {weekPlan.map((entry) => (
                          <div key={entry.day} className="flex items-center justify-between rounded-[20px] border border-white/10 bg-white/5 px-4 py-3">
                            <span className="font-medium">{entry.day}</span>
                            <span className="text-sm text-[color:var(--muted)]">{entry.meal}</span>
                          </div>
                        ))}
                      </div>
                    </div>
                    <div className={cn(panelClass, "p-6")}> 
                      <div className="mb-4 flex items-center gap-3">
                        <Sparkles className="h-5 w-5 text-[var(--accent-3)]" />
                        <h2 className="text-xl font-semibold">AI suggestions for you</h2>
                      </div>
                      <div className="space-y-4">
                        {personalizedSuggestions.map((item) => (
                          <button key={item.recipe.id} onClick={() => openRecipe(item.recipe.id)} className="w-full rounded-[22px] border border-white/10 bg-white/5 p-4 text-left transition hover:bg-white/8">
                            <div className="flex items-center justify-between gap-3">
                              <p className="font-semibold">{item.recipe.title}</p>
                              <span className="rounded-full bg-[var(--accent)]/20 px-2.5 py-1 text-xs">{item.match}%</span>
                            </div>
                            <p className="mt-2 text-sm leading-7 text-[color:var(--muted)]">Based on your pantry and saved preferences, this is one of your strongest next cooks.</p>
                          </button>
                        ))}
                      </div>
                    </div>
                  </div>
                </div>
              </section>
            </PageShell>
          )}
        </AnimatePresence>
      </main>

      <footer className="relative z-10 border-t border-white/6 px-4 py-8 md:px-8">
        <div className="mx-auto flex max-w-7xl flex-col gap-4 md:flex-row md:items-center md:justify-between">
          <div>
            <p className="font-display text-2xl">Ricette</p>
            <p className="text-sm text-[color:var(--muted)]">Cook with passion, share with love.</p>
          </div>
          <div className="flex flex-wrap gap-3 text-sm text-[color:var(--muted)]">
            <button onClick={() => setActivePage("home")}>Home</button>
            <button onClick={() => setActivePage("discover")}>Discover</button>
            <button onClick={() => setActivePage("community")}>Community</button>
            <button onClick={() => setActivePage("dashboard")}>Dashboard</button>
          </div>
        </div>
      </footer>

      <div className="fixed bottom-5 right-4 z-50 flex max-w-[calc(100vw-2rem)] flex-col items-end gap-3 md:right-8">
        <AnimatePresence>
          {chatOpen && (
            <motion.div
              initial={{ opacity: 0, y: 18, scale: 0.96 }}
              animate={{ opacity: 1, y: 0, scale: 1 }}
              exit={{ opacity: 0, y: 14, scale: 0.96 }}
              className="w-[22rem] max-w-full rounded-[28px] border border-white/10 bg-[color:var(--card-strong)] p-4 backdrop-blur-2xl shadow-[0_22px_80px_var(--shadow)]"
            >
              <div className="mb-4 flex items-center justify-between gap-3">
                <div className="flex items-center gap-3">
                  <div className="flex h-11 w-11 items-center justify-center rounded-2xl bg-[linear-gradient(135deg,var(--accent),#f39b46)] text-white">
                    <Bot className="h-5 w-5" />
                  </div>
                  <div>
                    <p className="font-semibold">Ricette AI</p>
                    <p className="text-xs uppercase tracking-[0.2em] text-[color:var(--muted)]">Cooking assistant</p>
                  </div>
                </div>
                <button onClick={() => setChatOpen(false)} className="rounded-full bg-white/6 p-2 text-[color:var(--muted)] transition hover:bg-white/10">
                  <X className="h-4 w-4" />
                </button>
              </div>

              <div className="max-h-80 space-y-3 overflow-y-auto pr-1">
                {chatMessages.map((message, index) => (
                  <div
                    key={`${message.role}-${index}`}
                    className={cn(
                      "rounded-2xl px-4 py-3 text-sm leading-6",
                      message.role === "assistant"
                        ? "bg-white/6 text-[color:var(--muted)]"
                        : "bg-[linear-gradient(135deg,var(--accent),#f39b46)] text-white",
                    )}
                  >
                    {message.text}
                  </div>
                ))}
              </div>

              <div className="mt-4 flex flex-wrap gap-2">
                {[
                  "Suggest a substitute",
                  "What can I make from my pantry?",
                  "What drink pairs well?",
                ].map((prompt) => (
                  <button
                    key={prompt}
                    onClick={() => sendChat(prompt)}
                    className="rounded-full border border-white/10 bg-white/5 px-3 py-2 text-xs text-[color:var(--muted)] transition hover:bg-white/10"
                  >
                    {prompt}
                  </button>
                ))}
              </div>

              <div className="mt-4 flex gap-3">
                <input
                  value={chatInput}
                  onChange={(event) => setChatInput(event.target.value)}
                  onKeyDown={(event) => {
                    if (event.key === "Enter") sendChat();
                  }}
                  placeholder="Ask Ricette AI..."
                  className="h-12 flex-1 rounded-2xl border border-white/10 bg-white/5 px-4 text-sm outline-none placeholder:text-[color:var(--muted)] focus:border-white/20"
                />
                <button onClick={() => sendChat()} className={buttonPrimary}>
                  <ArrowRight className="h-4 w-4" />
                </button>
              </div>
            </motion.div>
          )}
        </AnimatePresence>

        {!chatOpen && (
          <button onClick={() => setChatOpen(true)} className="flex h-16 w-16 items-center justify-center rounded-full bg-[linear-gradient(135deg,var(--accent),#f39b46)] text-white shadow-[0_20px_60px_rgba(215,75,57,0.4)] transition hover:-translate-y-1">
            <Bot className="h-7 w-7" />
          </button>
        )}
      </div>
    </div>
  );
}

function FilterSelect({
  label,
  value,
  onChange,
  options,
}: {
  label: string;
  value: string;
  onChange: (value: string) => void;
  options: string[];
}) {
  return (
    <label className="block space-y-2">
      <span className="text-sm font-medium text-[color:var(--muted)]">{label}</span>
      <div className="relative">
        <select
          value={value}
          onChange={(event) => onChange(event.target.value)}
          className="h-12 w-full appearance-none rounded-2xl border border-white/10 bg-white/5 px-4 pr-10 text-sm outline-none focus:border-white/20"
        >
          {options.map((option) => (
            <option key={option}>{option}</option>
          ))}
        </select>
        <ChevronDown className="pointer-events-none absolute right-4 top-1/2 h-4 w-4 -translate-y-1/2 text-[color:var(--muted)]" />
      </div>
    </label>
  );
}

function ToggleCard({ title, active, onClick }: { title: string; active: boolean; onClick: () => void }) {
  return (
    <button
      onClick={onClick}
      className={cn(
        "rounded-[20px] border px-4 py-4 text-left transition",
        active ? "border-[rgba(125,143,86,0.36)] bg-[rgba(125,143,86,0.12)]" : "border-white/10 bg-white/5 hover:bg-white/8",
      )}
    >
      <p className="font-medium">{title}</p>
      <p className="mt-1 text-sm text-[color:var(--muted)]">{active ? "Enabled" : "Tap to enable"}</p>
    </button>
  );
}

function RecipeCard({
  item,
  saved,
  onSave,
  onOpen,
  onCook,
}: {
  item: RankedRecipe;
  saved: boolean;
  onSave: (id: string) => void;
  onOpen: (id: string) => void;
  onCook: (id: string) => void;
}) {
  const { recipe, match, missing } = item;
  return (
    <motion.div
      whileHover={{ y: -6 }}
      transition={{ duration: 0.25 }}
      className="group overflow-hidden rounded-[28px] border border-white/10 bg-[color:var(--card-strong)] shadow-[0_20px_60px_var(--shadow)]"
    >
      <div className="relative h-52 overflow-hidden">
        <img src={recipe.image} alt={recipe.title} className="h-full w-full object-cover transition duration-700 group-hover:scale-105" />
        <div className="absolute inset-0 bg-[linear-gradient(180deg,transparent,rgba(0,0,0,0.75))]" />
        <div className="absolute left-4 right-4 top-4 flex items-center justify-between gap-3">
          <span className="rounded-full border border-white/12 bg-black/35 px-3 py-1 text-xs font-semibold text-white backdrop-blur-xl">
            {match}% match
          </span>
          <button
            onClick={() => onSave(recipe.id)}
            className="flex h-10 w-10 items-center justify-center rounded-full border border-white/12 bg-black/35 text-white backdrop-blur-xl transition hover:scale-105"
          >
            <Bookmark className={cn("h-4 w-4", saved && "fill-current text-[var(--accent-3)]")} />
          </button>
        </div>
        <div className="absolute bottom-4 left-4 right-4 flex items-end justify-between gap-4">
          <div>
            <p className="text-xs uppercase tracking-[0.22em] text-white/65">{recipe.cuisine}</p>
            <h3 className="mt-2 text-xl font-semibold text-white">{recipe.title}</h3>
          </div>
          <div className="rounded-full bg-white/14 px-3 py-1 text-xs text-white/80 backdrop-blur-xl">{recipe.rating} ★</div>
        </div>
      </div>
      <div className="space-y-4 p-5">
        <p className="text-sm leading-7 text-[color:var(--muted)]">{recipe.tagline}</p>
        <div className="flex flex-wrap gap-2 text-xs text-[color:var(--muted)]">
          <span className="rounded-full bg-white/6 px-3 py-2">{recipe.time} mins</span>
          <span className="rounded-full bg-white/6 px-3 py-2">{recipe.difficulty}</span>
          <span className="rounded-full bg-white/6 px-3 py-2">{recipe.calories} kcal</span>
          <span className="rounded-full bg-white/6 px-3 py-2">{recipe.budget}</span>
        </div>
        <div className="rounded-[22px] border border-white/10 bg-white/5 p-4 text-sm text-[color:var(--muted)]">
          Missing: {missing.slice(0, 3).join(", ") || "You have everything important for a strong version of this recipe."}
        </div>
        <div className="flex gap-3">
          <button onClick={() => onOpen(recipe.id)} className="flex-1 rounded-full border border-white/10 bg-white/6 px-4 py-3 text-sm font-semibold transition hover:bg-white/10">
            View Recipe
          </button>
          <button onClick={() => onCook(recipe.id)} className="flex-1 rounded-full bg-[linear-gradient(135deg,var(--accent),#f39b46)] px-4 py-3 text-sm font-semibold text-white shadow-[0_16px_40px_rgba(215,75,57,0.35)] transition hover:-translate-y-0.5">
            Cook Now
          </button>
        </div>
      </div>
    </motion.div>
  );
}

export default App;
