import React, { useState, useEffect, useMemo } from "react";
import {
  Search,
  MapPin,
  Home,
  Building2,
  Key,
  TrendingUp,
  ShieldCheck,
} from "lucide-react";

export default function HomePage() {
  const [searchQuery, setSearchQuery] = useState("");
  const [listingType, setListingType] = useState("Rent");

  const handleSearch = (e) => {
    e.preventDefault();
    window.location.href = `/properties?city=${searchQuery}&listingType=${listingType}`;
  };

  const cities = ["Abuja", "Lagos", "Jos", "Port Harcourt", "Kano", "Kaduna"];

  return (
    <div className="min-h-screen bg-white">
      {/* Navigation */}
      <nav className="border-b border-gray-100 px-6 py-4 flex items-center justify-between sticky top-0 bg-white z-50">
        <div className="flex items-center gap-8">
          <a href="/" className="text-2xl font-bold text-black tracking-tight">
            Naija<span className="text-green-600">Realty</span>
          </a>
          <div className="hidden md:flex items-center gap-6">
            <a
              href="/properties?listingType=Sale"
              className="text-gray-600 hover:text-black font-medium"
            >
              Buy
            </a>
            <a
              href="/properties?listingType=Rent"
              className="text-gray-600 hover:text-black font-medium"
            >
              Rent
            </a>
            <a
              href="/properties?listingType=ShortLet"
              className="text-gray-600 hover:text-black font-medium"
            >
              Short-let
            </a>
            <a
              href="/area-insights"
              className="text-gray-600 hover:text-black font-medium text-sm"
            >
              Area Insights
            </a>
          </div>
        </div>
        <div className="flex items-center gap-4">
          <a
            href="/signin"
            className="text-gray-600 hover:text-black font-medium"
          >
            Sign in
          </a>
          <a
            href="/register"
            className="bg-black text-white px-5 py-2 rounded-lg font-medium hover:bg-gray-800 transition-colors"
          >
            For Agents
          </a>
        </div>
      </nav>

      {/* Hero Section */}
      <section className="relative h-[600px] flex items-center justify-center bg-gray-900">
        <img
          src="https://images.pexels.com/photos/323780/pexels-photo-323780.jpeg?auto=compress&cs=tinysrgb&w=1200"
          alt="Modern Nigerian Architecture"
          className="absolute inset-0 w-full h-full object-cover opacity-60"
        />
        <div className="relative z-10 w-full max-w-4xl px-6 text-center">
          <h1 className="text-4xl md:text-6xl font-bold text-white mb-6 drop-shadow-lg">
            Find your perfect home in Nigeria
          </h1>
          <p className="text-xl text-gray-100 mb-10 drop-shadow-md">
            The most comprehensive property portal for buying, renting and
            short-letting.
          </p>

          <div className="bg-white p-2 rounded-2xl shadow-2xl">
            <div className="flex border-b border-gray-100 mb-2">
              {["Rent", "Sale", "ShortLet"].map((type) => (
                <button
                  key={type}
                  onClick={() => setListingType(type)}
                  className={`px-6 py-3 font-semibold transition-colors ${
                    listingType === type
                      ? "text-green-600 border-b-2 border-green-600"
                      : "text-gray-500 hover:text-black"
                  }`}
                >
                  {type === "ShortLet" ? "Short-let" : type}
                </button>
              ))}
            </div>
            <form
              onSubmit={handleSearch}
              className="flex flex-col md:flex-row gap-2"
            >
              <div className="flex-1 relative">
                <MapPin
                  className="absolute left-4 top-1/2 -translate-y-1/2 text-gray-400"
                  size={20}
                />
                <input
                  type="text"
                  placeholder="Enter city, neighborhood or area..."
                  value={searchQuery}
                  onChange={(e) => setSearchQuery(e.target.value)}
                  className="w-full pl-12 pr-4 py-4 rounded-xl border-none focus:ring-2 focus:ring-green-500 text-lg outline-none"
                />
              </div>
              <button
                type="submit"
                className="bg-green-600 text-white px-10 py-4 rounded-xl font-bold text-lg hover:bg-green-700 transition-colors flex items-center justify-center gap-2"
              >
                <Search size={24} />
                Search
              </button>
            </form>
          </div>
        </div>
      </section>

      {/* Featured Cities */}
      <section className="py-20 px-6 max-w-7xl mx-auto">
        <div className="flex items-center justify-between mb-10">
          <h2 className="text-3xl font-bold text-gray-900">
            Explore Properties by City
          </h2>
          <a
            href="/properties"
            className="text-green-600 font-semibold hover:underline"
          >
            View all properties
          </a>
        </div>
        <div className="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-4">
          {cities.map((city) => (
            <a
              key={city}
              href={`/properties?city=${city}`}
              className="group relative h-40 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition-shadow"
            >
              <div className="absolute inset-0 bg-black/30 group-hover:bg-black/40 transition-colors z-10" />
              <img
                src={`https://images.pexels.com/photos/1105766/pexels-photo-1105766.jpeg?auto=compress&cs=tinysrgb&w=400&city=${city}`}
                alt={city}
                className="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500"
              />
              <div className="absolute inset-0 flex items-center justify-center z-20">
                <span className="text-white font-bold text-xl">{city}</span>
              </div>
            </a>
          ))}
        </div>
      </section>

      {/* Value Proposition */}
      <section className="bg-gray-50 py-20">
        <div className="max-w-7xl mx-auto px-6 grid md:grid-cols-3 gap-12">
          <div className="text-center">
            <div className="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-6">
              <ShieldCheck className="text-green-600" size={32} />
            </div>
            <h3 className="text-xl font-bold mb-4">Verified Agents</h3>
            <p className="text-gray-600">
              We verify every agent on our platform to ensure a safe and secure
              property hunting experience.
            </p>
          </div>
          <div className="text-center">
            <div className="w-16 h-16 bg-blue-100 rounded-full flex items-center justify-center mx-auto mb-6">
              <TrendingUp className="text-blue-600" size={32} />
            </div>
            <h3 className="text-xl font-bold mb-4">Area Intelligence</h3>
            <p className="text-gray-600">
              Get insights into crime scores, power reliability, and flood risks
              before you commit.
            </p>
          </div>
          <div className="text-center">
            <div className="w-16 h-16 bg-orange-100 rounded-full flex items-center justify-center mx-auto mb-6">
              <Home className="text-orange-600" size={32} />
            </div>
            <h3 className="text-xl font-bold mb-4">Comprehensive Data</h3>
            <p className="text-gray-600">
              From land title types to agency fee breakdowns, we provide all the
              details you need upfront.
            </p>
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-black text-white py-20 px-6">
        <div className="max-w-7xl mx-auto grid md:grid-cols-4 gap-12">
          <div>
            <span className="text-2xl font-bold tracking-tight mb-6 block">
              Naija<span className="text-green-600">Realty</span>
            </span>
            <p className="text-gray-400">
              Nigeria's leading property marketplace, making property search
              transparent and reliable.
            </p>
          </div>
          <div>
            <h4 className="font-bold mb-6">Quick Links</h4>
            <ul className="space-y-4 text-gray-400">
              <li>
                <a
                  href="/properties?listingType=Sale"
                  className="hover:text-white"
                >
                  Buy Properties
                </a>
              </li>
              <li>
                <a
                  href="/properties?listingType=Rent"
                  className="hover:text-white"
                >
                  Rent Properties
                </a>
              </li>
              <li>
                <a
                  href="/properties?listingType=ShortLet"
                  className="hover:text-white"
                >
                  Short Lets
                </a>
              </li>
              <li>
                <a href="/area-insights" className="hover:text-white">
                  Area Statistics
                </a>
              </li>
            </ul>
          </div>
          <div>
            <h4 className="font-bold mb-6">Support</h4>
            <ul className="space-y-4 text-gray-400">
              <li>
                <a href="/help" className="hover:text-white">
                  Help Centre
                </a>
              </li>
              <li>
                <a href="/contact" className="hover:text-white">
                  Contact Us
                </a>
              </li>
              <li>
                <a href="/fraud-prevention" className="hover:text-white">
                  Fraud Prevention
                </a>
              </li>
              <li>
                <a href="/privacy" className="hover:text-white">
                  Privacy Policy
                </a>
              </li>
            </ul>
          </div>
          <div>
            <h4 className="font-bold mb-6">For Professionals</h4>
            <ul className="space-y-4 text-gray-400">
              <li>
                <a href="/register" className="hover:text-white">
                  Agent Registration
                </a>
              </li>
              <li>
                <a href="/pricing" className="hover:text-white">
                  Subscription Plans
                </a>
              </li>
              <li>
                <a href="/advertise" className="hover:text-white">
                  Advertise with Us
                </a>
              </li>
            </ul>
          </div>
        </div>
        <div className="max-w-7xl mx-auto mt-20 pt-10 border-t border-gray-800 text-center text-gray-500">
          <p>© 2026 NaijaRealty. All rights reserved.</p>
        </div>
      </footer>
    </div>
  );
}
